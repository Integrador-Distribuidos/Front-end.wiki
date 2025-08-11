
---

# **Documentação de CI/CD – Plataforma de Vendas com Múltiplos Estoques**

## **1. Objetivo**

O pipeline de CI/CD (Integração Contínua e Entrega Contínua) garante que o código do projeto seja testado, validado e disponibilizado em ambiente de produção ou homologação de forma automatizada, reduzindo erros manuais e acelerando entregas.

---

## **2. Ferramentas Utilizadas**

* **GitHub** – Controle de versão e hospedagem do repositório.
* **GitHub Actions** – Automação de pipelines de build, teste e deploy.
* **Docker** – Padronização de ambientes para build e execução.
* **Servidor de Produção** – VPS com Docker Compose configurado para rodar a aplicação.
* **NGINX** – Servidor reverso para direcionar tráfego.
* **Certbot (Let's Encrypt)** – Geração e renovação automática de certificados SSL.

---

## **3. Fluxo Geral**

1. **Push no repositório GitHub** (branch main).
2. **GitHub Actions** executa:

   * Build da imagem Docker para backend.
   * Execução de testes automatizados (quando implementados).
   * Ao passar nos testes, um script acessa o servidor via SSH.
   * Dentro do servidor, acessa a pasta do projeto.
3. **Servidor de Produção** recebe a atualização:

   * Pull da nova versão do código.
   * Reinício dos containers com `docker-compose`.
   * Aplicação migrações do banco (Django/FastAPI).
4. Aplicação disponível com **HTTPS** via NGINX.

---

## **4. Estrutura do Pipeline no GitHub Actions**

Arquivo `.github/workflows/deploy.yml` (exemplo simplificado):

```yaml
name: CI/CD Deploy

on:
  push:
    branches:
      - main

jobs:
  build-and-deploy:
    runs-on: ubuntu-latest

    steps:
      - name: Checar código
        uses: actions/checkout@v4

      - name: Login no Docker Hub
        uses: docker/login-action@v3
        with:
          username: ${{ secrets.DOCKER_USERNAME }}
          password: ${{ secrets.DOCKER_PASSWORD }}

      - name: Build e push imagem Backend
        run: |
          docker build -t usuario/projeto-backend ./backend
          docker push usuario/projeto-backend

      - name: Build e push imagem Frontend
        run: |
          docker build -t usuario/projeto-frontend ./frontend
          docker push usuario/projeto-frontend

      - name: Deploy via SSH
        uses: appleboy/ssh-action@v1.0.0
        with:
          host: ${{ secrets.SERVER_HOST }}
          username: ${{ secrets.SERVER_USER }}
          key: ${{ secrets.SERVER_SSH_KEY }}
          script: |
            cd /caminho/do/projeto
            docker-compose pull
            docker-compose up -d --build
            docker system prune -f
```

---

## **5. Estrutura de Deploy no Servidor**

* **Docker Compose** com serviços:

  * `backend` (Django REST ou FastAPI)
  * `frontend` (React)
  * `postgres` (Banco de dados)
  * `nginx` (reverse proxy)
  * `rabbitmq` (mensageria)
* Certificados SSL gerenciados pelo **Certbot** com renovação automática (`certbot renew` via cron job).

Exemplo de `docker-compose.prod.yml`:

```yaml
version: "3.8"
services:
  backend:
    image: usuario/projeto-backend:latest
    env_file: .env
    depends_on:
      - postgres
      - rabbitmq

  frontend:
    image: usuario/projeto-frontend:latest
    ports:
      - "3000:80"

  postgres:
    image: postgres:15
    env_file: .env.db
    volumes:
      - db_data:/var/lib/postgresql/data

  rabbitmq:
    image: rabbitmq:3-management
    ports:
      - "15672:15672"

  nginx:
    image: nginx:latest
    volumes:
      - ./nginx.conf:/etc/nginx/conf.d/default.conf
      - /etc/letsencrypt:/etc/letsencrypt
    ports:
      - "80:80"
      - "443:443"

volumes:
  db_data:
```

---

## **6. Segurança**

* Variáveis sensíveis armazenadas no **GitHub Secrets**.
* Acesso ao servidor via **chave SSH**.
* Comunicação criptografada com **HTTPS**.

---

## **7. Benefícios do Processo**

* Entregas rápidas e consistentes.
* Redução de falhas manuais.
* Padronização de ambientes.
* Fácil rollback para versão anterior.

---
