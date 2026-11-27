<div align="center">

# CIn Event Hub

### O hub de eventos acadêmicos do Centro de Informática da UFPE.

Centralização, descoberta e acompanhamento de palestras, workshops, hackathons e outras oportunidades acadêmicas — com cadastro administrativo e extração automatizada de eventos divulgados por e-mail.

**Projeto acadêmico · IESI 2026.2 · CIn / UFPE**

</div>

---

## Visão geral

O **CIn Event Hub** é uma aplicação web para reunir em um único ambiente a divulgação de eventos acadêmicos do Centro de Informática da Universidade Federal de Pernambuco. A plataforma oferece uma área pública para descoberta de eventos e uma área administrativa para gerenciamento e acompanhamento das rotinas de ingestão.

Além do cadastro manual, o backend integra-se à caixa institucional do Gmail para identificar mensagens relacionadas a eventos. Um parser estruturado tenta extrair os dados primeiro; quando necessário, o fluxo utiliza um modelo de linguagem por meio da API compatível com OpenAI do OpenRouter. Os dados extraídos passam por validação antes de serem publicados.

> **Escopo:** este repositório contém o frontend, o backend, o schema SQL, testes, infraestrutura local em Docker e documentação de desenvolvimento. Os arquivos de backlog e de entregas acadêmicas são mantidos em `docs/` como histórico do projeto.

## Funcionalidades

| Área | Recursos |
|---|---|
| **Descoberta pública** | Listagem cronológica, busca por palavra-chave, filtros por tipo, paginação, detalhes do evento e visualização de próximos eventos. |
| **Preferências** | Favoritar e consultar eventos favoritos. |
| **Administração** | Autenticação administrativa, criação, edição, listagem e exclusão de eventos. |
| **Ingestão por e-mail** | Leitura da caixa institucional via Gmail API, extração estruturada, fallback com IA, validação e identificação de mensagens repetidas. |
| **Observabilidade da extração** | Painel administrativo com contagens por status, execuções recentes, erros e alertas de extração incompleta. |
| **Manutenção** | Rotina agendada para remover eventos cuja data limite já passou, preservando os registros de log associados. |

## Arquitetura

A aplicação é organizada como uma SPA React consumindo uma API REST em FastAPI. O backend concentra regras de negócio em serviços, acesso a dados em repositórios e persistência em PostgreSQL por meio de SQLAlchemy.

```mermaid
flowchart TB
    U[Estudante / Administrador] --> FE[Frontend React]
    FE -->|HTTP / JSON| API[API FastAPI]
    API --> AUTH[Autenticação e autorização]
    API --> SVC[Serviços de aplicação]
    SVC --> REPO[Repositórios SQLAlchemy]
    REPO --> DB[(PostgreSQL)]

    GMAIL[Gmail API<br/>OAuth 2.0] --> ING[Serviço de extração]
    ING --> PARSER[Parser estruturado]
    PARSER -->|Dados insuficientes| LLM[OpenRouter / modelo configurado]
    LLM --> VALID[Validação de eventos]
    PARSER --> VALID
    VALID --> SVC

    JOB1[APScheduler<br/>Extração periódica] --> ING
    JOB2[APScheduler<br/>Limpeza de expirados] --> SVC
```

### Tecnologias principais

| Camada | Tecnologias |
|---|---|
| Frontend | React, React Router, Vite e CSS |
| Backend | Python 3.12, FastAPI, Pydantic e SQLAlchemy 2 |
| Banco de dados | PostgreSQL; driver `psycopg` |
| Autenticação | JWT, `python-jose` e hash de senha com bcrypt / Passlib |
| Ingestão de e-mail | Gmail API e OAuth 2.0 |
| Extração assistida por IA | OpenRouter com interface compatível com OpenAI; modelo configurável por ambiente |
| Agendamento | APScheduler |
| Infraestrutura local | Docker, Docker Compose e Nginx para servir o build do frontend |
| Testes | pytest no backend e testes Node no frontend; testes SQL próprios do banco |

Uma descrição arquitetural mais detalhada, incluindo responsabilidades e fluxos, está em [`docs/architecture/system-overview.md`](docs/architecture/system-overview.md). Os diagramas C4/UML existentes estão em [`docs/diagramas/`](docs/diagramas/).

## Começando

### Pré-requisitos

- Python 3.12 ou compatível com as dependências do backend.
- Node.js 20 ou superior e npm.
- PostgreSQL 13 ou superior (PostgreSQL 16 é a versão usada na configuração Docker do repositório).
- Git.
- Credenciais OAuth do Gmail e uma chave do provedor de IA apenas para executar a ingestão real por e-mail.

### 1. Obter o código

```bash
git clone https://github.com/lacavaalex/cin-event-hub.git
cd cin-event-hub
```

Use a branch de integração indicada pela equipe para obter o estado de desenvolvimento mais recente. A branch `main` pode não conter as funcionalidades que estão em desenvolvimento.

### 2. Preparar o banco

Crie um banco PostgreSQL e aplique o schema principal:

```bash
createdb cin_event_hub
psql -d cin_event_hub -v ON_ERROR_STOP=1 -f database/001_schema.sql
```

Para popular o ambiente local com dados de demonstração, os seeds disponíveis em `database/` podem ser executados conforme a ordem documentada em [`docs/db/migracao-postgresql.md`](docs/db/migracao-postgresql.md). Não execute seeds indiscriminadamente em ambientes com dados que devam ser preservados.

### 3. Configurar e iniciar o backend

```bash
cd backend
python -m venv .venv

# Linux / macOS
source .venv/bin/activate

# Windows PowerShell
# .venv\Scripts\Activate.ps1

pip install -r requirements-dev.txt
cp .env.example .env
```

Edite `backend/.env` e configure, no mínimo:

- `DATABASE_URL`: URL de conexão PostgreSQL no formato `postgresql+psycopg://usuario:senha@localhost:5432/cin_event_hub`.
- `SECRET_KEY` ou `JWT_SECRET_KEY`: chave forte para assinatura dos tokens JWT (mínimo de 32 caracteres no código atual).
- `ADMIN_EMAIL` e `ADMIN_PASSWORD`: credenciais do administrador inicial. Configure os dois juntos.

Para a extração real de e-mails, configure também os caminhos dos arquivos OAuth do Gmail e as variáveis do provedor de IA. Consulte o `.env.example` e a documentação de execução local antes de ativar os agendadores.

Inicie a API:

```bash
uvicorn app.main:app --reload
```

A API fica disponível, por padrão, em `http://localhost:8000`. A documentação interativa do FastAPI fica em `http://localhost:8000/docs` e o schema OpenAPI em `http://localhost:8000/openapi.json`.

### 4. Configurar e iniciar o frontend

Em outro terminal, na raiz do repositório:

```bash
cd frontend
npm ci
cp .env.example .env
```

O arquivo `frontend/.env` deve apontar `VITE_API_URL` para a API, normalmente `http://localhost:8000`.

```bash
npm run dev
```

O Vite informa no terminal o endereço local do frontend (normalmente `http://localhost:5173`).

### Execução com Docker Compose

O repositório contém `docker-compose.yml` e Dockerfiles para backend e frontend. O Compose lê variáveis de um arquivo `.env` **na raiz do repositório**. Não há, no snapshot documentado, um `.env.example` na raiz; portanto, configure esse arquivo a partir das variáveis efetivamente referenciadas no Compose e confira os nomes com `backend/.env.example` e `backend/app/core/config.py` antes de executar:

```bash
docker compose config
docker compose up --build
```

Não use um arquivo `.env` real em commits. Credenciais OAuth, tokens, senhas e chaves devem permanecer fora do Git.

## API

A API HTTP está documentada em [`docs/api/reference.md`](docs/api/reference.md). Os principais grupos são:

- `/auth`: login administrativo.
- `/events`: consulta pública, gerenciamento administrativo, favoritos e limpeza.
- `/extraction`: execução manual, alertas e status da extração de e-mails.

A especificação OpenAPI gerada pela aplicação é a referência executável do contrato em tempo de execução; consulte `/docs` com o backend iniciado.

## Testes e qualidade

Execute os comandos a partir da raiz do repositório, salvo indicação contrária:

```bash
# Testes do schema e dos seeds SQL
python database/run_tests.py

# Backend (requer PostgreSQL configurado para testes)
cd backend
pip install -r requirements-dev.txt
python -m pytest

# Frontend
cd ../frontend
npm ci
npm test
npm run lint
npm run build
```

Os detalhes da configuração de PostgreSQL e da execução dos testes estão em [`docs/db/migracao-postgresql.md`](docs/db/migracao-postgresql.md). Os testes cobrem, entre outros pontos, rotas, serviços, repositórios, parser, validação, minimização de dados e operações SQL.

## Documentação do projeto

O índice de toda a documentação está em [`docs/README.md`](docs/README.md). Os documentos mais importantes incluem:

| Documento | Conteúdo |
|---|---|
| [Visão arquitetural](docs/architecture/system-overview.md) | Componentes, responsabilidades e fluxos da aplicação. |
| [Referência da API](docs/api/reference.md) | Endpoints, autenticação, parâmetros e contratos. |
| [Decisões arquiteturais (ADRs)](docs/adr/README.md) | Registro das decisões técnicas e seus trade-offs. |
| [Migração para PostgreSQL](docs/db/migracao-postgresql.md) | Histórico, configuração e execução com PostgreSQL. |
| [Refatoração do banco](docs/db/refatoracao-banco.md) | Decisões de schema, compatibilidade e testes. |
| [Minimização de dados / LGPD](docs/dev_notes/lgpd-minimizacao-dados.md) | Tratamento de dados pessoais no processo de extração. |
| [Paginação de eventos](docs/dev_notes/paginacao-eventos.md) | Contrato e implementação da paginação. |
| [Documentação para contribuidores](docs/Dockerizacao-ApiGemini-deploy/Documentação%20para%20Contribuidores%20-%20CIn%20Event%20Hub.pdf) | Orientações existentes para desenvolvimento e colaboração. |
| [Documentação técnica de IA e execução local](docs/Dockerizacao-ApiGemini-deploy/Documentação%20Técnica%20-%20API%20OpenRouter%20e%20Execução%20Local.pdf) | Configuração da API de IA e execução local. |

## Segurança e privacidade

- Não versione arquivos `.env`, credenciais OAuth do Gmail, tokens, chaves de API ou senhas.
- A integração Gmail utiliza o escopo `gmail.readonly`; as credenciais ficam no servidor.
- O fluxo de extração foi implementado com minimização de dados pessoais nos registros, conforme [`docs/dev_notes/lgpd-minimizacao-dados.md`](docs/dev_notes/lgpd-minimizacao-dados.md).
- A autenticação administrativa usa JWT. Não presuma que todos os endpoints que recebem um identificador de usuário estejam protegidos pelo mesmo mecanismo: consulte a seção de segurança da [referência da API](docs/api/reference.md).

## Estado e limitações conhecidas

Este README descreve o código e a documentação disponíveis na branch de desenvolvimento inspecionada; não representa uma certificação de segurança, conformidade ou prontidão para produção. Antes de um deploy público, a equipe deve revisar especialmente:

1. A autorização dos endpoints de favoritos, que atualmente recebem o identificador do usuário pelo header `X-User-Id`.
2. A configuração de CORS do `backend/app/main.py`, que atualmente permite origens com `*` apesar dos comentários de configuração por ambiente.
3. A correspondência entre o healthcheck do Dockerfile do backend (`/health`) e a rota de health check atualmente exposta em `/`.
4. A correspondência entre variáveis do `docker-compose.yml`, `backend/.env.example` e `backend/app/core/config.py` — principalmente as configurações de Gmail e OpenRouter.
5. A consistência entre alguns documentos históricos de banco/extração e o estado mais recente dos models e do schema SQL. Use o código e o schema da branch que está sendo executada como fonte operacional.

Esses itens são apontamentos de revisão identificados na inspeção documental/estática, não afirmações de que todos estejam sendo explorados ou que tenham sido validados em produção.

## Contexto acadêmico

Desenvolvido no contexto da disciplina **Integração e Evolução de Sistemas de Informação (IESI)** do Centro de Informática da UFPE, período 2026.2.

---

<div align="center">

**CIn Event Hub** · CIn / UFPE

</div>
