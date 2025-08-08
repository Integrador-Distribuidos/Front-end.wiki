<h2>Serviço de Usuários</h2>

| Endpoint           | Método     | Descrição                |Código de Resposta        |
|--------------------|------------|--------------------------|--------------------------|
| /api/users/  | POST, GET| Cria e lista usuários    |201, 200|
| /api/users/{id}/  | GET, PUT, PATCH, DELETE| Retorna, edita e deleta usuários    |201|
| /api/users/me/ | GET | Retorna usuário logado | 200 |
| /api/users/{id}/make_admin/ | PATCH | Usuário vira admin | 201 |
| /api/users/{id}/update_cpf/ | PATCH | Adiciona CPF | 201 |
| /users/auth/google/  | POST       | Autenticação com Google    |201|
| /api/token/  | POST| Gera um token JWT para autenticação    |200|
| /api/token/refresh/  | POST| Gera um token JWT de refresh    |200|
| /api/addresses/ | POST, GET| Cria e lista endereços |201, 200|
| /api/addresses/{id}/set_default/ | PATCH | Torna endereço padrão | 201 |

***

<h2>Serviço de Lojas/Estoques</h2>

| Endpoint           | Método     | Descrição                |Código de Resposta        |
|--------------------|------------|--------------------------|--------------------------|
| /api/stores/  | POST, GET| Cria e lista lojas    |201, 200|
| /api/stores/{id}/  | GET, PUT, PATCH, DELETE| Retorna, edita e deleta lojas    |201|
| /api/orders/  | POST, GET| Cria e lista pedidos    |201, 200|
| /api/orders/{id}/  | GET, PUT, PATCH, DELETE| Retorna, edita e deleta pedidos    |201|
| /api/orders/{id}/items/  | GET, POST, PUT, DELETE| Retorna, edita e deleta pedidos    |201|
| /api/stocks/  | POST, GET| Cria e lista estoques    |201, 200|
| /api/stocks/{id}/  | GET, PUT, PATCH, DELETE| Retorna, edita e deleta estoques    |201|
| /api/products/  | POST, GET| Cria e lista produtos    |201, 200|
| /api/products/{id}/  | GET, PUT, PATCH, DELETE| Retorna, edita e deleta produtos    |201|
| /api/stocks/movements/  | POST, GET| Cria e lista movimentações de estoques    |201, 200|
| /api/stocks/movements/{id}/  | GET| Retorna movimentação específica    |200|
| /api/stocks/movements/product/{id}/  | GET| Retorna movimentação de um produto    |200|

***

<h2>Serviço de Pagamentos</h2>

| Endpoint           | Método     | Descrição                |Código de Resposta        |
|--------------------|------------|--------------------------|--------------------------|
| /api/invoices/  | POST, GET| Cria e lista faturas    |201, 200|
| /api/invoices/{id}/  | GET, PUT, PATCH, DELETE| Retorna, edita e deleta faturas    |201|
| /api/invoices-create/  | POST | Envia id da fatura ao Asaas    |201|
| /api/invoices/get_invoice_by_order_id/  | GET| Retorna fatura por pedido    |200|
| /api/invoices/qr-code/  | POST | Cria QRCode da fatura    |201|
| /api/invoices/sales_report/ | GET | Retorna relatório de vendas | 200 |