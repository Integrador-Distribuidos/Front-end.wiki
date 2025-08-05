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