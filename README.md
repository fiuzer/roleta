# Roleta SaaS (Twitch + YouTube Live)

Plataforma web multiusuário para sorteios de live com painel em tempo real e overlays para OBS.

## Stack
- Backend: FastAPI + Uvicorn
- DB: PostgreSQL + SQLAlchemy 2.0
- Migrações: Alembic
- Realtime e controle: Redis Pub/Sub + WebSocket
- Worker: `app.workers.chat_worker`
- Frontend: Jinja2 + Tailwind + JS

## Funcionalidades principais
- Cadastro/login por email/senha
- Login/cadastro social no painel: Google e GitHub
- Conexão OAuth de streaming: Twitch e YouTube
- Criação de sorteios por streamer (multi-tenant)
- Captura simultânea de chat (Twitch + YouTube Live)
- Deduplicação por plataforma/usuário
- Sorteio justo com `secrets.choice`
- Auditoria de ações em `audit_logs`
- Exportação de participantes em CSV
- Histórico de vencedores (resumido + completo)
- 2 overlays separados para OBS:
  - Banner (ticker)
  - Roleta circular animada
- Tema claro/escuro com persistência no navegador

## Estrutura (resumo)
```text
app/
  api/
  core/
  db/
  models/
  schemas/
  services/
  static/
  templates/
  workers/
alembic/
tests/
```

## Requisitos
- Docker + Docker Compose

## Setup rápido
1. Copie o arquivo de ambiente:
   - `cp .env.example .env`
2. Preencha as variáveis do `.env` com seus dados.
3. Suba os serviços:
   - `docker compose up -d --build`
4. Rode as migrações:
   - `docker compose exec app alembic upgrade head`
5. Abra o app:
   - `http://localhost:8000`

## Fluxo de uso
1. Crie conta ou entre com Google/GitHub.
2. Conecte Twitch e YouTube no dashboard.
3. Crie um sorteio.
4. Abra a página do sorteio e use os controles:
   - Abrir, Fechar, Limpar, Sortear, Exportar CSV.
5. Copie as URLs de overlay para o OBS:
   - Overlay banner
   - Overlay roleta

## OAuth (resumo de configuração)
Use o mesmo domínio/base URL da aplicação e configure os callbacks abaixo no provedor:

- Twitch:
  - `/oauth/twitch/callback`
- Google (YouTube OAuth):
  - `/oauth/google/callback`
- Google (login social no painel):
  - `/auth/google/callback`
- GitHub (login social no painel):
  - `/auth/github/callback`

## Endpoints úteis
- Health: `/health`
- Metrics: `/metrics`
- Demo visual: `/demo`

## Comandos úteis
- Logs app: `docker compose logs -f app`
- Logs worker: `docker compose logs -f worker`
- Status containers: `docker compose ps`
- Testes: `python -m pytest -q`
- Rebuild app/worker: `docker compose up -d --build app worker`

## Segurança
- Tokens OAuth são criptografados em repouso (Fernet)
- CSRF nos formulários
- Rate limit básico em endpoints de controle
- Isolamento por usuário em todas as ações de giveaway
- Token assinado para acesso a overlay

## Antes de subir no GitHub
- Confirme que `.env` não está versionado
- Use apenas placeholders em `.env.example`
- Revogue/rotacione qualquer credencial já exposta
