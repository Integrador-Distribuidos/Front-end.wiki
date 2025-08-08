<h2>Arquitetura de Microsserviços<h2>
<p>A arquitetura do sistema será baseada no estilo de microsserviços, adotando uma estrutura distribuída e desacoplada. Cada funcionalidade principal, como autenticação, gerenciamento de estoques e lojas, criação de pagamentos, será implementada como um serviço independente. Essa abordagem favorece a escalabilidade, manutenção e resiliência, além de permitir a implantação distribuída em diferentes localidades.</p>

<h3>Nossos serviços</h3>
<UL>
<LI><b>Serviço de Usuários:</b> Responsável pela autenticação, gerencia login e cadastro de usuários pelo próprio sistema e pelo google;</LI>
<LI><b>Serviço de Lojas/Estoques:</b> Gerencia o cadastro de lojas, estoques, produtos, movimentações de produtos entre estoques e pedidos;</LI>
<LI><b>Serviço de Pagamentos:</b> Responsável por criar faturas para cada pedido.</LI>
</UL>