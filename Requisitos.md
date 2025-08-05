<h1>Documento de Requisitos</h1>
<p>Estimativas de tempo: 1, 2, 3, 5, 8 e 13</p>
<p>Prioridades: baixa, média e alta</p>

<table>
  <thead>
    <tr>
      <th>Título: Cadastro de Produtos</th>
      <th>Prioridade: Alta</th>
      <th>Estimativa: 5 (Escala fibonacci)</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td colspan="3"><b>História de Usuário</b>: Como administrador, eu quero cadastrar novos produtos no sistema informando nome, descrição, preço e SKU, para que eles possam ser disponibilizados para venda e controle de estoque.
      </td>
    </tr>
    <tr>
      <td colspan="3"><b>Critério de Aceitação</b>: Após logar no sistema, deve ser possível criar um novo produto informando todos os campos obrigatórios. Após isso, o produto cadastrado deve aparecer imediatamente na listagem dos produtos.
      </td>
    </tr>
  </tbody>
</table>

***

<table>
  <thead>
    <tr>
      <th>Título: Cadastro de Centros de Estoque</th>
      <th>Prioridade: Alta</th>
      <th>Estimativa: 5 (Escala fibonacci)</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td colspan="3"><b>História de Usuário</b>: Como administrador, eu quero cadastrar diferentes centros de estoque, informando nome e localização, para que o sistema possa gerenciar o estoque distribuído corretamente.
      </td>
    </tr>
    <tr>
      <td colspan="3"><b>Critério de Aceitação</b>: Deve ser possível criar um novo centro de estoque com nome e endereço.
      </td>
    </tr>
  </tbody>
</table>

***

<table>
  <thead>
    <tr>
      <th>Título: Movimentação entre Estoques</th>
      <th>Prioridade: Alta</th>
      <th>Estimativa: 8 (Escala fibonacci)</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td colspan="3"><b>História de Usuário</b>: Como administrador, eu quero movimentar produtos entre centros de estoque, para ajustar a disponibilidade conforme a necessidade operacional.
      </td>
    </tr>
    <tr>
      <td colspan="3"><b>Critério de Aceitação</b>: Deve ser possível selecionar origem, destino e quantidade para a movimentação. Após isso, a quantidade no estoque de origem deve diminuir e no estoque de destino aumentar. Por fim, movimentações devem ser registradas em um histórico.
      </td>
    </tr>
  </tbody>
</table>

***

<table>
  <thead>
    <tr>
      <th>Título: Realizar pagamentos</th>
      <th>Prioridade: Média</th>
      <th>Estimativa: 8 (Escala fibonacci)</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td colspan="3"><b>História de Usuário</b>: Como cliente, eu quero realizar o pagamento dos meus pedidos através de uma API externa de pagamentos, para concluir a compra com segurança e praticidade.
      </td>
    </tr>
    <tr>
      <td colspan="3"><b>Critério de Aceitação</b>: Após a criação do pedido, deve ser gerado um link ou processo para pagamento via API. O status do pedido deve ser atualizado automaticamente após confirmação do pagamento.
      </td>
    </tr>
  </tbody>
</table>

***

<table>
  <thead>
    <tr>
      <th>Título: Realizar cadastro</th>
      <th>Prioridade: Média</th>
      <th>Estimativa: 3 (Escala fibonacci)</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td colspan="3"><b>História de Usuário</b>: Como um usuário, eu quero conseguir realizar meu cadastro podendo escolher entre um cadastro provido pelo sistema ou utilizando o Google.
      </td>
    </tr>
    <tr>
      <td colspan="3"><b>Critério de Aceitação</b>: Ao abrir o site, seleciono a opção de novo cadastro e lá insiro minhas credenciais dependendo da forma escolhida. Após a validação, é criada minha conta de usuário.
      </td>
    </tr>
  </tbody>
</table>

***

<table>
  <thead>
    <tr>
      <th>Título: Visualização de Estoque por Centro</th>
      <th>Prioridade: Média</th>
      <th>Estimativa: 3 (Escala fibonacci)</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td colspan="3"><b>História de Usuário</b>: Como administrador, eu quero visualizar a quantidade disponível de um produto em cada centro de estoque, para informar os clientes com precisão.
      </td>
    </tr>
    <tr>
      <td colspan="3"><b>Critério de Aceitação</b>: Deve ser possível selecionar um produto e visualizar seu estoque em cada centro registrado. Se um centro estiver sem estoque do produto, isso deve ser indicado visualmente.
      </td>
    </tr>
  </tbody>
</table>

***