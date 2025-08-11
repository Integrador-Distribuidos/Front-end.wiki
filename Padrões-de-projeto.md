<h2>Strategy</h2>
<p>O padrão de projeto <strong>Strategy</strong> foi utilizado no código para permitir a flexibilidade no cálculo do valor total de um pedido, de acordo com diferentes estratégias de cálculo. Ao aplicar esse padrão, o cálculo do total do pedido é realizado de maneira modular, podendo ser alterado facilmente sem modificar o restante da lógica do código.</p>

<p>Cada estratégia implementa apenas o cálculo do total para um tipo específico de pedido. Se surgir a necessidade de alterar ou corrigir a lógica para um tipo de cálculo, a alteração pode ser feita diretamente na classe correspondente, sem interferir nas demais partes do código</p>

<OL>
<LI>Class OrderTotalCalculationStrategy (interface):</LI>
<p>Define um contrato para o cálculo do total de um pedido. Essa classe é abstrata e exige que qualquer implementação forneça uma forma de calcular o total para um pedido específico.</p>

```python
class OrderTotalCalculationStrategy(ABC):
    @abstractmethod
    def calculate_total(self, db, order_id: int):
        pass
```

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
</OL>