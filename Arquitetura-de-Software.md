<h2>Arquitetura de Microsserviços<h2>
<p>A arquitetura do sistema será baseada no estilo de microsserviços, adotando uma estrutura distribuída e desacoplada. Cada funcionalidade principal, como autenticação, gerenciamento de estoques e lojas, criação de pagamentos, será implementada como um serviço independente. Essa abordagem favorece a escalabilidade, manutenção e resiliência, além de permitir a implantação distribuída em diferentes localidades.</p>


***


<h3>Nossos serviços</h3>
<UL>
<LI><b>Serviço de Usuários:</b> Responsável pela autenticação, gerencia login e cadastro de usuários pelo próprio sistema e pelo google;</LI>
<LI><b>Serviço de Lojas/Estoques:</b> Gerencia o cadastro de lojas, estoques, produtos, movimentações de produtos entre estoques e pedidos;</LI>
<LI><b>Serviço de Pagamentos:</b> Responsável por criar faturas para cada pedido.</LI>
</UL>


***


<h2>Modelo C4</h2>
<h3>C1: Diagrama de Contexto</h3>

<img width="766"  alt="C4 level1 drawio" src="https://github.com/user-attachments/assets/2995dc61-dc7f-4ef2-b7d9-c0d7ba202cbd" />


<h3>C2: Diagrama de Container</h3>

<img alt="containerc4" src="https://github.com/user-attachments/assets/86df7f06-a6d1-4f43-a03a-ae475bd4728f" />

<h3>C3: Diagrama de Componentes(Usuários)</h3>
<img  alt="C3Usuarios drawio" src="https://github.com/user-attachments/assets/59817a5a-b53a-493b-8fc3-6aa028efa0a0" />

<h3>C3: Diagrama de Componentes(Pagamentos)</h3>
<img  alt="c4components" src="https://github.com/user-attachments/assets/5bf1a687-6016-4576-9219-611a4d7d28bb" />

<h3>C3: Diagrama de Componentes(Lojas e Estoques)</h3>
<img alt="c4componentssas" src="https://github.com/user-attachments/assets/74705314-3c37-48ef-b9de-a690e9ed658b" />
