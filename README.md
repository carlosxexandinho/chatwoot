# Chatwoot - Deploy com Docker

Deploy do Chatwoot em produção usando Docker Compose.

Documentação oficial: https://developers.chatwoot.com/self-hosted/deployment/docker

---

## Pré-requisitos

- Docker >= 20.10.10
- Docker Compose >= v2.14.1

---

## Passo a passo

### 1. Configure as variáveis de ambiente

Edite o arquivo `.env` e defina ao menos:

| Variável | Descrição |
|---|---|
| `SECRET_KEY_BASE` | Chave secreta Rails (gere com `rake secret` ou use um hex longo) |
| `POSTGRES_PASSWORD` | Senha do PostgreSQL |
| `REDIS_PASSWORD` | Senha do Redis |
| `FRONTEND_URL` | URL pública da aplicação (ex: `https://chat.seudominio.com`) |

A senha do Postgres também deve estar definida no `docker-compose.yaml` (variável `POSTGRES_PASSWORD` do serviço `postgres`).

### 2. Prepare o banco de dados

```bash
docker compose run --rm rails bundle exec rails db:chatwoot_prepare
```

### 3. Suba os serviços

```bash
docker compose up -d
```

### 4. Verifique se está rodando

```bash
curl -I http://localhost:3000/api
# Esperado: HTTP 200
```

---

## Atualização

```bash
# Baixe as novas imagens
docker compose pull

# Reinicie os containers
docker compose up -d

# Rode as migrations
docker compose run --rm rails bundle exec rails db:chatwoot_prepare
```

---

## Acessar o Rails Console

```bash
docker exec -it $(basename $(pwd))-rails-1 sh -c 'RAILS_ENV=production bundle exec rails c'
```

---

## Nginx como proxy reverso (recomendado)

Configure o Nginx para redirecionar o tráfego para `127.0.0.1:3000`:

```nginx
server {
  server_name chat.seudominio.com;

  set $upstream 127.0.0.1:3000;
  underscores_in_headers on;

  location /.well-known {
    alias /var/www/ssl-proof/chatwoot/.well-known;
  }

  location / {
    proxy_pass_header Authorization;
    proxy_pass http://$upstream;
    proxy_set_header Upgrade $http_upgrade;
    proxy_set_header Connection "upgrade";
    proxy_set_header Host $host;
    proxy_set_header X-Forwarded-Proto $scheme;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_http_version 1.1;
    proxy_buffering off;
    client_max_body_size 0;
    proxy_read_timeout 36000s;
    proxy_redirect off;
  }

  listen 80;
}
```

Para SSL com Let's Encrypt:

```bash
apt install certbot python3-certbot-nginx
certbot --webroot -w /var/www/ssl-proof/chatwoot/ -d seudominio.com -i nginx
```

---

## Serviços e portas

| Serviço | Porta (local) | Descrição |
|---|---|---|
| `rails` | `127.0.0.1:3000` | Servidor web |
| `sidekiq` | — | Worker de background jobs |
| `postgres` | `127.0.0.1:5432` | Banco de dados |
| `redis` | `127.0.0.1:6379` | Cache e filas |

> As portas estão vinculadas apenas ao `localhost` por segurança. Use Nginx como proxy para expor à internet.

---

## Edição Community (CE)

Para usar a edição open source, altere a tag da imagem no `docker-compose.yaml`:

```yaml
image: chatwoot/chatwoot:latest-ce
```
