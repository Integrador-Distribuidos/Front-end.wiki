<h2>Strategy</h2>
<p>O padrão de projeto <strong>Strategy</strong> foi utilizado no código para permitir a flexibilidade no cálculo do valor total de um pedido, de acordo com diferentes estratégias de cálculo. Ao aplicar esse padrão, o cálculo do total do pedido é realizado de maneira modular, podendo ser alterado facilmente sem modificar o restante da lógica do código.</p>

<p>Cada estratégia implementa apenas o cálculo do total para um tipo específico de pedido. Se surgir a necessidade de alterar ou corrigir a lógica para um tipo de cálculo, a alteração pode ser feita diretamente na classe correspondente, sem interferir nas demais partes do código</p>

<OL>
<LI>OrderTotalCalculationStrategy</LI>
<p>Define um contrato para o cálculo do total de um pedido. Essa classe é abstrata e exige que qualquer implementação forneça uma forma de calcular o total para um pedido específico.</p>

```python
class OrderTotalCalculationStrategy(ABC):
    @abstractmethod
    def calculate_total(self, db, order_id: int):
        pass
```


***


<LI>RegularOrderTotalCalculation e DiscountedOrderTotalCalculation</LI>
<p>São implementações concretas da estratégia. Cada uma dessas classes calcula o total de um pedido de uma maneira diferente. A classe RegularOrderTotalCalculation calcula o total normalmente, somando os subtotais dos itens do pedido, enquanto DiscountedOrderTotalCalculation aplica um desconto de 10% sobre o valor total.</p>

```python
class RegularOrderTotalCalculation(OrderTotalCalculationStrategy):
    def calculate_total(self, db, order_id: int):
        items = db.query(order_item.OrderItem).filter(order_item.OrderItem.id_order == order_id).all()
        total = sum(item.subtotal for item in items)
        return total

class DiscountedOrderTotalCalculation(OrderTotalCalculationStrategy):
    def calculate_total(self, db, order_id: int):
        items = db.query(order_item.OrderItem).filter(order_item.OrderItem.id_order == order_id).all()
        total = sum(item.subtotal for item in items)
        total *= 0.90  # Aplica o desconto de 10%
        return total
```


***


<LI>recalculate_order_total</LI>
<p>Esse método é responsável por recalcular o total de um pedido utilizando uma estratégia específica de cálculo. O método aceita uma instância da estratégia, permitindo que diferentes comportamentos de cálculo sejam aplicados.</p>

```python
def recalculate_order_total(order_id: int, db: Session, strategy: OrderTotalCalculationStrategy):
    total_value = strategy.calculate_total(db, order_id)
    db_order = db.query(order.Order).filter(order.Order.id_order == order_id).first()
    db_order.total_value = total_value
    db.commit()
```


***


<LI>Aplicação:</LI>

```python
@router.delete("/api/orders/items/{id}/", status_code=status.HTTP_204_NO_CONTENT)
def delete_order_item(id: int, db: Session = Depends(get_db), user_data: dict = Depends(get_current_user)):
    item = db.query(order_item.OrderItem).filter(order_item.OrderItem.id_order_item == id).first()
    if not item:
        raise HTTPException(status_code=404, detail="Item do pedido não encontrado")

    order_id = item.id_order
    db.delete(item)
    db.commit()

    #strategy = DiscountedOrderTotalCalculation()
    strategy = RegularOrderTotalCalculation()
    recalculate_order_total(order_id, db, strategy)
    return {"detail": "Item do pedido deletado com sucesso"}

```

</OL>

<h2>Command</h2>
<p>O objetivo da implementação do padrão Command foi desacoplar a lógica de negócios das views, tornando o código mais modular, reutilizável, e fácil de testar. O padrão permite encapsular cada operação como um objeto independente (comando) que pode ser executado, sem a necessidade de modificar diretamente a lógica nas views.</p>

<OL>
<LI>Utilização</LI>
<p>A aplicação foi realizada nas funcionalidades de <stronger>make_admin</stronger> e <stronger>update_cpf</stronger> , que estavam inicialmente com a lógica diretamente nas views.</p>

```python
from rest_framework.exceptions import PermissionDenied, ValidationError
from users_service.users.models import User

class MakeAdminCommand:
    def __init__(self, user, requester):
        self.user = user
        self.requester = requester

    def execute(self):
        if self.user != self.requester:
            raise PermissionDenied("Você não pode modificar o tipo de outro usuário.")

        if self.user.type != User.UserType.CLIENT:
            raise ValidationError("Este usuário já é admin.")

        self.user.type = User.UserType.ADMIN
        self.user.save()
        return self.user

```


***


```python
from rest_framework.exceptions import ValidationError

class UpdateCpfCommand:
    def __init__(self, user, cpf):
        self.user = user
        self.cpf = cpf

    def execute(self):
        if self.user.cpf:
            raise ValidationError("CPF já preenchido.")

        if len(self.cpf) != 11:
            raise ValidationError("CPF inválido.")
        
        # Lógica de atualização do CPF
        self.user.cpf = self.cpf
        self.user.save()
        return self.user


```

<LI>Aplicação dos comandos na views</LI>

```python
    @action(detail=True, methods=["patch"], permission_classes=[permissions.IsAuthenticated])
    def make_admin(self, request, pk=None):
        user = self.get_object()
        
        try:
            command = MakeAdminCommand(user, request.user)
            updated_user = command.execute()
        except (PermissionDenied, ValidationError) as e:
            return Response({"detail": str(e)}, status=status.HTTP_400_BAD_REQUEST)

        return Response(UserSerializer(updated_user).data, status=status.HTTP_200_OK)
```


***


```python
    @action(detail=True, methods=["patch"], permission_classes=[permissions.IsAuthenticated])
    def update_cpf(self, request, pk=None):
        user = self.get_object()
        cpf = request.data.get("cpf")

        try:
            command = UpdateCpfCommand(user, cpf)
            updated_user = command.execute()
        except ValidationError as e:
            return Response({"detail": str(e)}, status=status.HTTP_400_BAD_REQUEST)

        return Response({"detail": "CPF atualizado com sucesso!"}, status=status.HTTP_200_OK)

```

</OL>