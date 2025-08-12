Claro! Vou adaptar a documentação para englobar os 3 serviços principais da plataforma (exemplo: backend, frontend e um microsserviço adicional, tipo `stock-service` ou `rabbitmq`), mostrando o CI/CD completo para eles.

---

# **Documentação de CI/CD – Plataforma de Vendas com Múltiplos Estoques (3 Serviços)**

## **1. Objetivo**

Garantir que os três serviços principais do projeto sejam construídos, testados e implantados automaticamente com segurança, consistência e agilidade, reduzindo erros manuais e acelerando a entrega contínua.

---

## **2. Ferramentas Utilizadas**

* **GitHub** – Controle de versão e repositório central.
* **GitHub Actions** – Pipeline para build, testes e deploy automatizados.
* **Docker & Docker Hub** – Construção, armazenamento e distribuição das imagens dos serviços.
* **Servidor VPS** – Hospedagem e execução via Docker Compose.
* **NGINX** – Proxy reverso para rotear e servir HTTPS.
* **Certbot (Let's Encrypt)** – Emissão e renovação automática dos certificados SSL.

---

## **3. Serviços Abrangidos**

1. **backend** — API Django REST ou FastAPI.
2. **frontend** — Aplicação React.
3. **stock-service** (ou outro microsserviço) — serviço adicional, ex: gestão de estoques ou RabbitMQ para mensageria.

---

## **4. Fluxo Geral**

1. Push na branch `main` no GitHub.
2. GitHub Actions executa:

   * Checkout do código.
   * Build e push das imagens Docker para os 3 serviços (backend, frontend e stock-service).
   * (Opcional) Execução de testes automatizados em cada serviço.
3. Se os testes passarem, conectar via SSH no servidor.
4. No servidor:

   * Atualizar o código (pull).
   * Atualizar imagens com `docker-compose pull`.
   * Subir/atualizar containers com `docker-compose up -d --build`.
5. Aplicação servida com HTTPS via NGINX + Certbot.

---

## **5. Exemplo de Pipeline no GitHub Actions**

Arquivo `.github/workflows/deploy.yml`:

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
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Login Docker Hub
        uses: docker/login-action@v3
        with:
          username: ${{ secrets.DOCKER_USERNAME }}
          password: ${{ secrets.DOCKER_PASSWORD }}

      - name: Build and push Backend image
        run: |
          docker build -t usuario/projeto-backend ./backend
          docker push usuario/projeto-backend

      - name: Build and push Frontend image
        run: |
          docker build -t usuario/projeto-frontend ./frontend
          docker push usuario/projeto-frontend

      - name: Build and push Stock Service image
        run: |
          docker build -t usuario/projeto-stock-service ./stock-service
          docker push usuario/projeto-stock-service

      - name: Deploy on server via SSH
        uses: appleboy/ssh-action@v1.0.0
        with:
          host: ${{ secrets.SERVER_HOST }}
          username: ${{ secrets.SERVER_USER }}
          key: ${{ secrets.SERVER_SSH_KEY }}
          script: |
            cd /caminho/do/projeto
            git pull origin main
            docker-compose pull
            docker-compose up -d --build
            docker system prune -f
```

---

## **6. Estrutura do `docker-compose.prod.yml` no servidor**

```yaml
version: "3.8"
services:
  backend:
    image: usuario/projeto-backend:latest
    env_file: .env.backend
    depends_on:
      - postgres
      - rabbitmq

  frontend:
    image: usuario/projeto-frontend:latest
    ports:
      - "3000:80"

  stock-service:
    image: usuario/projeto-stock-service:latest
    env_file: .env.stockservice
    depends_on:
      - rabbitmq

  postgres:
    image: postgres:15
    env_file: .env.postgres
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

## **7. Configuração NGINX para proxy reverso com SSL**

```nginx
server {
    listen 80;
    server_name meusite.com www.meusite.com;
    return 301 https://$host$request_uri;
}

server {
    listen 443 ssl;
    server_name server-stocks.stock2sell.shop;

    ssl_certificate /etc/letsencrypt/live/server-stocks.stock2sell.shop/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/server-stocks.stock2sell.shop/privkey.pem;
    include /etc/letsencrypt/options-ssl-nginx.conf;
    ssl_dhparam /etc/letsencrypt/ssl-dhparams.pem;

    location /api/ {
        proxy_pass http://backend:8000/;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }

    location /stock/ {
        proxy_pass http://stock-service:8001/;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }

    location / {
        proxy_pass http://frontend:80/;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

---

## **8. Segurança**

* Variáveis sensíveis separadas em arquivos `.env` específicos para cada serviço.
* GitHub Secrets para credenciais e chaves.
* Deploy via chave SSH.
* Comunicação segura com HTTPS.

---

## **9. Benefícios**

* Pipeline unificado para os 3 serviços.
* Build, teste e deploy automatizados e isolados.
* Flexibilidade para expandir para novos microsserviços.
* Garantia de ambiente padronizado com Docker.
* HTTPS com Certbot para segurança.

---

Se quiser posso ajudar a gerar exemplos prontos de `.env`, dockerfiles ou configuração específica para cada serviço! Quer?
