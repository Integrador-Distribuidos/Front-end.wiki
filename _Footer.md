
# Auditoria

### Objetivo

O módulo de auditoria foi implementado para **registrar modificações nas operações sensíveis** envolvendo estoques, garantindo **rastreabilidade, segurança e transparência** das alterações feitas por diferentes usuários e serviços.

---

### Estrutura da Tabela de Auditoria
As tabelas de auditoria armazenan os registros de auditoria relacionados a alterações nos dados de estoque, produtos, movimentações e etc.:
Exemplo:
```python
class StockAudit(Base):
    __tablename__ = "stock_audit"

    id_stock_audit = Column(Integer, primary_key=True, index=True)
    id_stock = Column(Integer)
    operation = Column(String)  # Ex: 'create', 'update', 'delete'
    old_data = Column(JSON)     # Estado anterior do objeto
    new_data = Column(JSON)     # Estado atualizado do objeto
    changed_by = Column(Integer)  # ID do usuário responsável pela operação
    date = Column(TIMESTAMP(timezone=True), server_default=func.now(), nullable=False)
```

---

### Identificação do Usuário (JWT)

* O **ID do usuário (`changed_by`)** é extraído a partir do **token JWT** enviado junto à requisição (via header Authorization).
* O token JWT é **gerado e validado pelo um microserviço de usuários**.
* Após a validação do token, o ID do usuário autenticado é acessado e incluído no registro de auditoria, permitindo rastreabilidade.

---

### Operações Auditadas

* **CREATE:** novo estoque ou vínculo de produto criado.
* **UPDATE:** alteração nos dados como quantidade, local, status, etc.
* **DELETE:** exclusões de estoques ou movimentações críticas.

Cada operação grava o estado anterior (`old_data`) e o novo (`new_data`) para permitir comparações e rastreamento de mudanças.

---

### Gatilhos de Auditoria

* As operações de auditoria são **registradas diretamente via lógica do serviço**, nos pontos onde há alterações relevantes no banco de dados.
* Utiliza-se o SQLAlchemy ORM para interceptar e gravar as mudanças no momento da transação.

---

### Exemplo de Registro

```json
{
  "id_stock": 3,
  "operation": "update",
  "old_data": {
    "quantity": 10
  },
  "new_data": {
    "quantity": 5
  },
  "changed_by": 42,
  "date": "2025-08-05T14:33:12.456Z"
}
```

---

### Uso dos Logs de Auditoria

* **Consulta para histórico de mudanças**.
* Suporte a **relatórios de segurança** ou compliance.
* Ajuda na **reversão manual de erros críticos** com base no histórico.

