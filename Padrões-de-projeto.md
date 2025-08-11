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
</OL>