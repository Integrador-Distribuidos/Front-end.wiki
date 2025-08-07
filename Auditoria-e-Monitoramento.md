
### Objetivo

O módulo de auditoria foi implementado para **registrar modificações nas operações sensíveis** envolvendo estoques, garantindo **rastreabilidade, segurança e transparência** das alterações feitas por diferentes usuários e serviços.

---

### Estrutura da Tabela de Auditoria
As tabelas de auditoria armazenan os registros de auditoria relacionados a alterações nos dados de estoque, produtos, movimentações e etc.:
* Exemplo:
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

A operação **CREATE:** grava apenas o estado novo (`new_data`). A operação **UPDATE:** grava o estado anterior (`old_data`) e o novo (`new_data`) para permitir comparações e rastreamento de mudanças e a operação **DELETE:** grava o estado anterior (`old_data`).

---

### Gatilhos de Auditoria

* As operações de auditoria são **registradas diretamente via lógica do serviço**, nos pontos onde há alterações relevantes no banco de dados.
* Utiliza-se o SQLAlchemy ORM para interceptar e gravar as mudanças no momento da transação.

---

### Exemplo de Registro

```json

{
  "operation": "CREATE",
  "id_product": 17,
  "changed_by": 4,
  "new_data": {
    "id_product": 17,
    "id_stock": 17,
    "name": "Notebook Acer Nitro V15",
    "image": "product_17,jpeg",
    "description": "Notebook gamer com alto desempenho para jogos e tarefas pesadas.",
    "price": 4899.99,
    "sku": "1002345678",
    "category": "Informática",
    "quantity": 10,
    "creation_date": "2025-08-04",
    "created_by": 4
  },
  "id_product_audit": 22,
  "old_data": null,
  "date": "2025-08-04T04:54:27.512654+00:00"
}

{
  "operation": "UPDATE",
  "id_product": 2,
  "changed_by": 4,
  "new_data": {
    "id_product": 2,
    "id_stock": null,
    "name": "Cafeteira Elétrica Mondial",
    "image": "product_2.png",
    "description": "Cafeteira com capacidade para 18 cafés, sistema corta-pingos e jarra de vidro.",
    "price": 129.9,
    "sku": "CAF-MON-001",
    "category": "Eletrodomésticos",
    "quantity": 50,
    "creation_date": "2025-08-04",
    "created_by": null
  },
  "id_product_audit": 20,
  "old_data": {
    "id_product": 2,
    "id_stock": null,
    "name": "Cafeteira Elétrica Mondial",
    "image": "product_2.png",
    "description": "Cafeteira com capacidade para 18 cafés.",
    "price": 139.9,
    "sku": "CAF-MON-001",
    "category": "Eletrodomésticos",
    "quantity": 45,
    "creation_date": "2025-08-03",
    "created_by": null
  },
  "date": "2025-08-04T04:41:10.747762+00:00"
}

{
  "operation": "DELETE",
  "id_product": 23,
  "changed_by": 2,
  "new_data": null,
  "id_product_audit": 72,
  "old_data": {
    "id_product": 23,
    "id_stock": 15,
    "name": "Notebook Acer Nitro V15",
    "image": "product_23.jpeg",
    "description": "Notebook gamer com processador Intel i7 de 13ª geração, 16GB RAM, SSD 512GB e placa de vídeo RTX 4050.",
    "price": 4899.90,
    "sku": "ACER-NITRO-V15-RTX",
    "category": "Informática",
    "quantity": 12,
    "creation_date": "2025-08-04",
    "created_by": 2
  },
  "date": "2025-08-04T13:18:54.722552+00:00"
}


```

---

### Uso dos Logs de Auditoria

* **Consulta para histórico de mudanças**.
* Suporte a **relatórios de segurança** ou compliance.
* Ajuda na **reversão manual de erros críticos** com base no histórico.

