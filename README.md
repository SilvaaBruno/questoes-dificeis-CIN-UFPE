<div align="center">

# CIn Event Hub

### Um ponto de encontro para os eventos e oportunidades acadêmicas do Centro de Informática da UFPE.

**Da caixa de entrada institucional à descoberta de eventos: captura automatizada, extração inteligente, validação e publicação em uma única plataforma.**

<p>
  <img src="https://img.shields.io/badge/Python-3.12-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python 3.12" />
  <img src="https://img.shields.io/badge/FastAPI-0.115-009688?style=flat-square&logo=fastapi&logoColor=white" alt="FastAPI" />
  <img src="https://img.shields.io/badge/SQLAlchemy-2.0-D71F00?style=flat-square&logo=sqlalchemy&logoColor=white" alt="SQLAlchemy 2" />
  <img src="https://img.shields.io/badge/PostgreSQL-16-4169E1?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL 16" />
  <img src="https://img.shields.io/badge/React-19-149ECA?style=flat-square&logo=react&logoColor=white" alt="React 19" />
  <img src="https://img.shields.io/badge/Vite-8-646CFF?style=flat-square&logo=vite&logoColor=white" alt="Vite 8" />
  <img src="https://img.shields.io/badge/Docker-Compose-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker Compose" />
  <img src="https://img.shields.io/badge/Nginx-1.27-009639?style=flat-square&logo=nginx&logoColor=white" alt="Nginx" />
  <img src="https://img.shields.io/badge/OpenRouter-LLM-6B4EFF?style=flat-square&logo=openai&logoColor=white" alt="OpenRouter" />
  <img src="https://img.shields.io/badge/IESI-2026.2-8A2BE2?style=flat-square" alt="IESI 2026.2" />
</p>

[Visão geral](#visão-geral) · [Funcionalidades](#funcionalidades) · [Tecnologias](#tecnologias) · [Arquitetura](#arquitetura) · [Banco de dados](#modelo-de-dados) · [Início rápido](#início-rápido) · [Equipe](#equipe-e-contribuições)

**Projeto acadêmico desenvolvido no contexto da disciplina Integração e Evolução de Sistemas de Informação (IESI) — Centro de Informática, Universidade Federal de Pernambuco (CIn-UFPE).**

</div>

---

## Sumário

- [Visão geral](#visão-geral)
- [O problema](#o-problema)
- [Funcionalidades](#funcionalidades)
- [Tecnologias](#tecnologias)
- [Arquitetura](#arquitetura)
- [Fluxo de extração inteligente](#fluxo-de-extração-inteligente)
- [Modelo de dados](#modelo-de-dados)
  - [DER conceitual (notação de Chen)](#der-conceitual-notação-de-chen)
  - [Modelo relacional](#modelo-relacional)
- [Jornadas de uso](#jornadas-de-uso)
- [API](#api)
- [Início rápido](#início-rápido)
- [Testes e qualidade](#testes-e-qualidade)
- [Estrutura do repositório](#estrutura-do-repositório)
- [Documentação complementar](#documentação-complementar)
- [Equipe e contribuições](#equipe-e-contribuições)
- [Decisões e limitações conhecidas](#decisões-e-limitações-conhecidas)

---

## Visão geral

O **CIn Event Hub** é uma plataforma web para centralizar a divulgação de eventos acadêmicos do Centro de Informática da UFPE. O sistema reúne duas frentes que se complementam:

1. **Descoberta:** estudantes e visitantes consultam eventos em uma interface web, com listagem cronológica, busca, filtros e páginas de detalhes.
2. **Ingestão automatizada:** o backend consulta uma caixa institucional do Gmail, interpreta comunicados acadêmicos, utiliza um modelo de linguagem quando a extração convencional não é suficiente e aplica validações antes de registrar os resultados.

A plataforma também disponibiliza um painel administrativo para autenticação de curadores, gerenciamento de eventos e acompanhamento da rotina de extração.

> [!IMPORTANT]
> O projeto é uma aplicação acadêmica em evolução. As funcionalidades descritas refletem a implementação observada na branch `develop` durante a preparação desta versão do README. Recursos em branches ou Pull Requests ainda não integrados não são tratados como parte da versão consolidada.

## O problema

O anúncio de oportunidades acadêmicas costuma estar distribuído entre e-mails, comunicados e diferentes canais. Isso dificulta acompanhar o que está acontecendo, encontrar informações essenciais e manter uma listagem organizada.

O CIn Event Hub propõe um fluxo centralizado:

- **Capturar** comunicados da caixa institucional;
- **Interpretar** mensagens estruturadas e textos livres;
- **Validar** os dados extraídos e descartar registros incompletos ou inválidos;
- **Evitar duplicidades** quando um novo e-mail é apenas um lembrete de evento já cadastrado;
- **Disponibilizar** os eventos em uma interface única e em um painel de gerenciamento.

## Funcionalidades

<table>
  <thead>
    <tr>
      <th>Área</th>
      <th>Funcionalidades</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>🌐 Consulta pública</strong></td>
      <td>Listagem cronológica de eventos ativos e não expirados; busca por título ou descrição; filtros por tipo; destaque de eventos da semana; página de detalhes; acesso ao link de inscrição e opção de adicionar à agenda.</td>
    </tr>
    <tr>
      <td><strong>🛡️ Painel administrativo</strong></td>
      <td>Autenticação de administradores com JWT; listagem administrativa; criação, edição e exclusão de eventos; visualização de eventos expirados; painel de status e alertas de extração.</td>
    </tr>
    <tr>
      <td><strong>📨 Extração de e-mails</strong></td>
      <td>Leitura da caixa institucional via Gmail API e OAuth 2.0; parser heurístico; fallback para modelo de linguagem via OpenRouter; normalização, validação, desduplicação e registro do resultado.</td>
    </tr>
    <tr>
      <td><strong>⏱️ Processos automáticos</strong></td>
      <td>Varredura periódica de e-mails e rotina agendada de limpeza de eventos expirados, com fuso horário de referência <code>America/Recife</code>.</td>
    </tr>
    <tr>
      <td><strong>🎨 Experiência visual</strong></td>
      <td>Interface React responsiva, tema claro/escuro, navegação pública e área administrativa.</td>
    </tr>
  </tbody>
</table>

### Tipos de evento

`Palestra` · `Workshop` · `Hackathon` · `Outro`

## Tecnologias

As tecnologias estão organizadas por responsabilidade dentro da solução.

| Camada | Tecnologias | Responsabilidade |
|---|---|---|
| **Frontend** | React 19, React Router 7, Vite 8, JavaScript, CSS | Interface SPA, navegação, estados de tela, busca, filtros e consumo da API. |
| **Backend** | Python 3.12, FastAPI, Pydantic, SQLAlchemy 2 | API REST, validação de entrada, regras de negócio e persistência. |
| **Banco de dados** | PostgreSQL 16, SQL, psycopg 3 | Persistência relacional, integridade referencial, restrições e índices. |
| **Captura de e-mails** | Gmail API, Google OAuth 2.0 | Acesso de leitura à caixa institucional e obtenção de mensagens. |
| **Inteligência artificial** | OpenRouter, API compatível com OpenAI | Fallback de extração para mensagens que o parser heurístico não consegue interpretar. |
| **Agendamento** | APScheduler | Execução periódica da extração e da limpeza de eventos expirados. |
| **Autenticação** | JWT, Passlib, bcrypt | Autenticação administrativa e proteção das rotas restritas. |
| **Infraestrutura** | Docker, Docker Compose, Nginx | Empacotamento e execução dos componentes da aplicação. |
| **Qualidade** | Pytest, HTTPX, pytest-mock, ESLint, Node Test Runner | Testes automatizados, integração e análise estática. |

### Tecnologias por componente

<details>
<summary><strong>Backend e dados</strong></summary>

<p>
  <img src="https://img.shields.io/badge/Python-3.12-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/FastAPI-REST-009688?style=flat-square&logo=fastapi&logoColor=white" alt="FastAPI" />
  <img src="https://img.shields.io/badge/Pydantic-Validation-E92063?style=flat-square" alt="Pydantic" />
  <img src="https://img.shields.io/badge/SQLAlchemy-ORM-D71F00?style=flat-square&logo=sqlalchemy&logoColor=white" alt="SQLAlchemy" />
  <img src="https://img.shields.io/badge/PostgreSQL-Relational-4169E1?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL" />
  <img src="https://img.shields.io/badge/Psycopg-3-336791?style=flat-square" alt="Psycopg" />
  <img src="https://img.shields.io/badge/APScheduler-Jobs-4B8BBE?style=flat-square" alt="APScheduler" />
</p>

</details>

<details>
<summary><strong>Frontend e interface</strong></summary>

<p>
  <img src="https://img.shields.io/badge/React-19-149ECA?style=flat-square&logo=react&logoColor=white" alt="React" />
  <img src="https://img.shields.io/badge/React_Router-7-CA4245?style=flat-square&logo=reactrouter&logoColor=white" alt="React Router" />
  <img src="https://img.shields.io/badge/Vite-8-646CFF?style=flat-square&logo=vite&logoColor=white" alt="Vite" />
  <img src="https://img.shields.io/badge/JavaScript-ESM-F7DF1E?style=flat-square&logo=javascript&logoColor=111111" alt="JavaScript" />
  <img src="https://img.shields.io/badge/CSS-Custom-663399?style=flat-square&logo=css3&logoColor=white" alt="CSS" />
</p>

</details>

<details>
<summary><strong>Integrações e infraestrutura</strong></summary>

<p>
  <img src="https://img.shields.io/badge/Gmail_API-OAuth_2.0-EA4335?style=flat-square&logo=gmail&logoColor=white" alt="Gmail API" />
  <img src="https://img.shields.io/badge/OpenRouter-LLM-6B4EFF?style=flat-square&logo=openai&logoColor=white" alt="OpenRouter" />
  <img src="https://img.shields.io/badge/Docker-Compose-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker" />
  <img src="https://img.shields.io/badge/Nginx-Web_Server-009639?style=flat-square&logo=nginx&logoColor=white" alt="Nginx" />
  <img src="https://img.shields.io/badge/JWT-Auth-000000?style=flat-square&logo=jsonwebtokens&logoColor=white" alt="JWT" />
</p>

</details>

## Arquitetura

A solução utiliza uma arquitetura cliente-servidor em **três camadas lógicas**: apresentação (SPA React), aplicação (API FastAPI) e dados (SQLAlchemy/PostgreSQL). O backend é um **monólito modular**: API REST, regras de negócio, extração de e-mails e tarefas agendadas pertencem à mesma aplicação FastAPI, sem divisão em microserviços. As integrações externas são acessadas por esse backend.

```mermaid
flowchart LR
    subgraph CLIENTES[Clientes]
        WEB["Navegador\nReact + Vite"]
        ADMIN["Curador\nPainel administrativo"]
    end

    subgraph BACKEND[Servidor de aplicação · FastAPI]
        API["API REST\nRouters + Pydantic"]
        SERVICES["Serviços\nRegras de negócio"]
        REPOS["Repositories\nSQLAlchemy"]
        JOBS["APScheduler\nExtração + limpeza"]
    end

    subgraph DADOS[Persistência]
        DB[("PostgreSQL")]
    end

    subgraph EXTERNOS[Integrações externas]
        GMAIL["Gmail API\nOAuth 2.0"]
        LLM["OpenRouter\nModelo de linguagem"]
    end

    WEB -->|"HTTPS / JSON"| API
    ADMIN -->|"HTTPS + JWT"| API
    API --> SERVICES
    SERVICES --> REPOS
    REPOS --> DB
    JOBS --> GMAIL
    GMAIL --> JOBS
    JOBS --> SERVICES
    SERVICES --> LLM
    LLM --> SERVICES

    classDef client fill:#E8F3FF,stroke:#2673B8,color:#15324B,stroke-width:1.5px;
    classDef app fill:#EAF7F2,stroke:#168567,color:#123D32,stroke-width:1.5px;
    classDef storage fill:#FFF4DF,stroke:#C78313,color:#553A0A,stroke-width:1.5px;
    classDef external fill:#F3ECFF,stroke:#7952B3,color:#38245A,stroke-width:1.5px;
    class WEB,ADMIN client;
    class API,SERVICES,REPOS,JOBS app;
    class DB storage;
    class GMAIL,LLM external;
```

### Responsabilidades por camada

| Camada | Responsabilidade |
|---|---|
| **Frontend** | Apresentar eventos, controlar navegação e estados da interface e consumir os endpoints REST. |
| **API** | Receber requisições, validar payloads com Pydantic, aplicar autenticação e delegar operações aos serviços. |
| **Services** | Concentrar as regras de negócio: eventos, autenticação, extração, validação, favoritos e limpeza. |
| **Repositories** | Encapsular consultas e operações de persistência com SQLAlchemy. |
| **PostgreSQL** | Garantir persistência, chaves estrangeiras, restrições `CHECK`, unicidade e índices. |
| **Jobs** | Executar rotinas periódicas sem depender de uma requisição do navegador. |

### Estilo arquitetural e organização do projeto

| Conceito | Como é aplicado no CIn Event Hub |
|---|---|
| **Arquitetura em três camadas** | **Apresentação:** React SPA no navegador. **Aplicação:** FastAPI, routers, services e agendadores. **Dados:** repositories, modelos SQLAlchemy e PostgreSQL. |
| **Monólito modular** | O backend é implantado como uma aplicação FastAPI. Os módulos de autenticação, eventos, favoritos e extração são separados por responsabilidade, mas não são serviços independentes. |
| **Arquitetura em camadas no backend** | As rotas recebem requisições e validam entradas; os services concentram regras de negócio; repositories encapsulam o acesso aos dados; models representam o mapeamento ORM. |
| **Separação inspirada em MVC** | Os routers exercem o papel de controllers, os models representam os dados e a interface React concentra as views. Não é um MVC clássico renderizado no servidor: frontend e backend são aplicações separadas que se comunicam por REST/JSON. |
| **Frontend SPA** | React e React Router controlam páginas e navegação no cliente; o backend fornece os dados por endpoints REST. |
| **Fluxo de versionamento inspirado em GitFlow** | O histórico utiliza `main`, `develop` e branches de trabalho `feature/*` e `fix/*`, com Pull Requests para integrar alterações. É uma adaptação do fluxo, não uma afirmação de adoção de todas as regras formais do GitFlow. |

## Fluxo de extração inteligente

O motor de extração combina regras determinísticas com um modelo de linguagem. A IA é usada como **fallback** quando o parser convencional não consegue obter os dados necessários; ela não substitui a etapa de validação.

```mermaid
flowchart TD
    START([Execução manual ou agendada]) --> GMAIL[Consultar Gmail API]
    GMAIL --> NEW{Mensagem já registrada?}
    NEW -- Sim --> DUP[Contabilizar duplicata]
    NEW -- Não --> PARSER[Parser heurístico]
    PARSER --> PARSE_OK{Campos suficientes?}
    PARSE_OK -- Sim --> VALIDATE[Validação autônoma]
    PARSE_OK -- Não --> AI[OpenRouter · modelo configurado]
    AI --> AI_EVENT{É um evento com dados suficientes?}
    AI_EVENT -- Não --> LOG_IGNORE[Registrar ignorado ou extração incompleta]
    AI_EVENT -- Sim --> VALIDATE
    VALIDATE --> VALID{Dados íntegros e data válida?}
    VALID -- Não --> LOG_INVALID[Registrar descarte / alerta]
    VALID -- Sim --> SAME{Evento ativo semelhante\ncom a mesma data?}
    SAME -- Sim --> LOG_DUP[Registrar lembrete duplicado]
    SAME -- Não --> SAVE[Persistir evento]
    SAVE --> LOG_OK[Registrar extração processada]
    DUP --> END([Fim do ciclo])
    LOG_IGNORE --> END
    LOG_INVALID --> END
    LOG_DUP --> END
    LOG_OK --> END

    classDef input fill:#E8F3FF,stroke:#2673B8,color:#15324B;
    classDef decision fill:#FFF4DF,stroke:#C78313,color:#553A0A;
    classDef ai fill:#F3ECFF,stroke:#7952B3,color:#38245A;
    classDef success fill:#EAF7F2,stroke:#168567,color:#123D32;
    classDef log fill:#F3F4F6,stroke:#6B7280,color:#1F2937;
    class GMAIL,PARSER input;
    class NEW,PARSE_OK,AI_EVENT,VALID,SAME decision;
    class AI ai;
    class SAVE,LOG_OK success;
    class DUP,LOG_IGNORE,LOG_INVALID,LOG_DUP log;
```

### Etapas do pipeline

1. **Captura:** o `GmailClient` acessa mensagens pela Gmail API com OAuth 2.0 e escopo de leitura.
2. **Idempotência:** mensagens cujo `gmail_message_id` já consta no histórico não são processadas novamente.
3. **Parser:** regras heurísticas tentam extrair título, data, hora, local, tipo, descrição e link.
4. **Fallback de IA:** quando faltam dados, o `GeminiClient` chama um endpoint compatível com a API OpenAI por meio do OpenRouter, usando o modelo configurado no ambiente.
5. **Validação:** o serviço verifica a estrutura e os requisitos mínimos, incluindo a data do evento.
6. **Desduplicação:** antes de persistir, o serviço procura evento ativo semelhante com a mesma data.
7. **Persistência e histórico:** eventos aceitos são gravados; os demais resultados ficam registrados com status para consulta administrativa.

O remetente é reduzido ao domínio e os dados pessoais identificados em campos de log são mascarados. O corpo integral do e-mail não é persistido pelo fluxo descrito na documentação de minimização.

## Modelo de dados

Os diagramas abaixo representam o schema de `database/001_schema.sql` da branch `develop`. O administrador **não** é uma tabela separada: ele é um registro de `usuario` com `is_admin = TRUE`.

### DER conceitual (notação de Chen)

O diagrama conceitual usa retângulos para entidades, elipses para atributos principais e losangos para relacionamentos. Para manter a leitura simples, ele destaca identificadores e atributos que diferenciam cada entidade; todas as colunas e seus tipos aparecem no modelo relacional logo abaixo.

```mermaid
flowchart TB
    U["USUARIO"]:::entidade
    E["EVENTO"]:::entidade
    X["EXTRACAO"]:::entidade

    CAD{"CADASTRA"}:::relacao
    FAV{"FAVORITA"}:::relacao
    VINC{"VINCULA"}:::relacao

    U_ID(["id_usuario · PK"]):::atributo
    U_EMAIL(["email · UNIQUE"]):::atributo
    U_ADMIN(["is_admin"]):::atributo

    E_ID(["id_event · PK"]):::atributo
    E_ADMIN(["admin_id · FK opcional"]):::atributo
    E_TITLE(["title"]):::atributo
    E_DATE(["int_event_date"]):::atributo

    X_ID(["id · PK"]):::atributo
    X_MSG(["gmail_message_id · UNIQUE"]):::atributo
    X_STATUS(["status"]):::atributo
    X_EVENT(["event_id · FK opcional"]):::atributo

    U --- U_ID
    U --- U_EMAIL
    U --- U_ADMIN

    E --- E_ID
    E --- E_ADMIN
    E --- E_TITLE
    E --- E_DATE

    X --- X_ID
    X --- X_MSG
    X --- X_STATUS
    X --- X_EVENT

    U ---|"0..N"| CAD
    CAD ---|"0..1"| E

    U ---|"N"| FAV
    FAV ---|"M"| E

    E ---|"0..N"| VINC
    VINC ---|"0..1"| X

    classDef entidade fill:#DCEBFF,stroke:#2B6CB0,color:#17365D,stroke-width:2px;
    classDef atributo fill:#F8FAFC,stroke:#94A3B8,color:#263238,stroke-width:1px;
    classDef relacao fill:#FFF2CC,stroke:#C28A16,color:#604500,stroke-width:2px;
```

**Como interpretar os relacionamentos:**

- **USUARIO — CADASTRA — EVENTO:** um usuário pode estar associado a zero ou muitos eventos; cada evento pode ter zero ou um usuário responsável (`events.admin_id` é opcional).
- **USUARIO — FAVORITA — EVENTO:** relacionamento muitos-para-muitos. No banco, ele é implementado pela tabela associativa `favorito`.
- **EVENTO — VINCULA — EXTRACAO:** um evento pode ser referenciado por zero ou muitos registros de extração; cada registro de extração pode apontar para zero ou um evento (`extracao.event_id` é opcional).

**Decisões do modelo conceitual atual:**

- Não existem tabelas separadas `USUARIO COMUM` e `ADMINISTRADOR`. A distinção é feita pelo atributo `usuario.is_admin`.
- `FAVORITA` é um relacionamento no DER; sua implementação relacional é a tabela `favorito`.
- `EXTRACAO` representa o histórico de processamento de mensagens, e não uma entidade de e-mail associada independente.

### Modelo relacional

O diagrama abaixo representa as quatro tabelas de `database/001_schema.sql`. Os blocos usam cores diferentes para distinguir as tabelas; os nomes das colunas e os tipos correspondem ao SQL versionado.

```mermaid
flowchart LR
    U["<b>usuario</b><br/>id_usuario INTEGER · PK<br/>nome VARCHAR(90) · NOT NULL<br/>email VARCHAR(200) · UK · NOT NULL<br/>senha_hash VARCHAR(100) · NOT NULL<br/>nome_perfil VARCHAR(50) · NOT NULL<br/>is_admin BOOLEAN · NOT NULL<br/>dt_cadastro DATE · NOT NULL"]:::usuario

    E["<b>events</b><br/>id_event INTEGER · PK<br/>admin_id INTEGER · FK · NULL<br/>title VARCHAR(200) · NOT NULL<br/>description TEXT · NOT NULL<br/>capacity INTEGER · NULL<br/>event_type VARCHAR(50) · NOT NULL<br/>int_event_date DATE · NOT NULL<br/>int_event_time TIME · NOT NULL<br/>end_event_date DATE · NULL<br/>end_event_time TIME · NULL<br/>event_location VARCHAR(200) · NOT NULL<br/>registration_link VARCHAR(500) · NOT NULL<br/>status VARCHAR(20) · NOT NULL<br/>origin VARCHAR(20) · NOT NULL<br/>created_at TIMESTAMPTZ · NOT NULL<br/>updated_at TIMESTAMPTZ · NOT NULL"]:::evento

    X["<b>extracao</b><br/>id INTEGER · PK<br/>gmail_message_id VARCHAR(64) · UK · NOT NULL<br/>source_email VARCHAR(255) · NOT NULL<br/>status VARCHAR(20) · NOT NULL<br/>extracted_data JSON · NULL<br/>error_message VARCHAR(500) · NULL<br/>event_id INTEGER · FK · NULL<br/>created_at TIMESTAMPTZ · NOT NULL"]:::extracao

    F["<b>favorito</b><br/>id_usuario INTEGER · PK/FK<br/>id_events INTEGER · PK/FK<br/><i>PK composta: id_usuario + id_events</i>"]:::favorito

    U -->|"1 : 0..N · admin_id"| E
    E -->|"1 : 0..N · event_id"| X
    U -->|"1 : 0..N · id_usuario"| F
    E -->|"1 : 0..N · id_events"| F

    classDef usuario fill:#E5F2FF,stroke:#3B82F6,color:#1E3A8A,stroke-width:2px;
    classDef evento fill:#E7F8EE,stroke:#2F855A,color:#1F4D36,stroke-width:2px;
    classDef extracao fill:#FFF4D6,stroke:#C58A15,color:#664A0B,stroke-width:2px;
    classDef favorito fill:#F0E7FF,stroke:#805AD5,color:#432C70,stroke-width:2px;
```

**Legenda:** `PK` = chave primária; `FK` = chave estrangeira; `UK` = valor único; `NULL` = coluna que aceita ausência de valor. As ligações indicam que uma linha da tabela de origem pode estar associada a zero ou muitas linhas da tabela de destino; a obrigatoriedade do lado oposto depende da nulabilidade da FK.

**Diferenças em relação ao modelo histórico:** a estrutura antiga descrita em documentos de modelagem não corresponde mais ao SQL atual. A versão atual não possui a tabela `EMAIL_ASSOCIADO`, nem colunas `thread_id`, `body_hash`, `prompt` ou `texto_entrada`. A identificação única da mensagem está em `extracao.gmail_message_id`; os dados extraídos ficam em `extracted_data` (JSON), e o corpo integral do e-mail não é persistido.

### Integridade e índices

| Regra no banco | Implementação |
|---|---|
| Identidade de usuário | `usuario.id_usuario` como chave primária e `email` único. |
| Tipos de evento aceitos | `Palestra`, `Workshop`, `Hackathon` e `Outro`. |
| Link de inscrição | URL `http(s)` obrigatória para eventos manuais; eventos extraídos podem não possuir link. |
| Capacidade | Quando informada, deve ser maior que zero. |
| Período do evento | Data e hora de término devem ser informadas em conjunto; o término não pode anteceder o início. |
| Histórico de extração | `gmail_message_id` único; `event_id` usa `ON DELETE SET NULL`. |
| Favoritos | Chave primária composta e exclusão em cascata para usuário e evento. |
| Consulta pública | Índice parcial para eventos ativos e ordenação cronológica; índices por tipo e título. |

> [!NOTE]
> O schema atual contém quatro tabelas (`usuario`, `events`, `extracao` e `favorito`). Os documentos de banco em `docs/db/` registram decisões e etapas anteriores da evolução; em caso de divergência de nomenclatura ou estrutura, confira o SQL versionado na branch que está sendo executada.

## Jornadas de uso

### Visitante: descobrir um evento

```mermaid
flowchart LR
    A([Acessar a plataforma]) --> B[Home · lista de eventos]
    B --> C[Buscar por palavra-chave]
    B --> D[Filtrar por tipo]
    B --> E[Ver destaque da semana]
    C --> F[Selecionar evento]
    D --> F
    E --> F
    F --> G[Página de detalhes]
    G --> H[Consultar data, hora e local]
    G --> I[Abrir link de inscrição]
    G --> J[Adicionar à agenda]

    classDef start fill:#E8F3FF,stroke:#2673B8,color:#15324B;
    classDef action fill:#EAF7F2,stroke:#168567,color:#123D32;
    classDef terminal fill:#FFF4DF,stroke:#C78313,color:#553A0A;
    class A start;
    class B,C,D,E,F,G,H action;
    class I,J terminal;
```

### Curador: gerenciar a plataforma

```mermaid
sequenceDiagram
    actor Curador
    participant SPA as Frontend React
    participant API as FastAPI
    participant DB as PostgreSQL

    Curador->>SPA: Acessa /login e envia credenciais
    SPA->>API: POST /auth/login
    API->>DB: Localiza usuario e verifica hash
    DB-->>API: Registro com is_admin = TRUE
    API-->>SPA: JWT
    SPA->>SPA: Guarda token e libera /admin
    Curador->>SPA: Consulta eventos do painel
    SPA->>API: GET /events/admin + Bearer JWT
    API->>DB: Consulta eventos
    DB-->>API: Eventos
    API-->>SPA: Lista administrativa
    Curador->>SPA: Cria, edita ou exclui evento
    SPA->>API: POST /events · PUT /events/{id} · DELETE /events/{id}
    API->>DB: Valida regras e persiste alteração
    DB-->>API: Resultado
    API-->>SPA: Resposta HTTP
```

### Automação: acompanhar a caixa institucional

A rotina de extração é iniciada pelo ciclo de vida do FastAPI quando `EXTRACTION_ENABLED` está habilitado e as credenciais do Gmail estão disponíveis. O intervalo padrão é de **720 minutos (12 horas)**. A limpeza de eventos expirados é executada diariamente às **03:00 em `America/Recife`**, salvo configuração diferente.

## API

A API é documentada automaticamente pelo FastAPI. Com o backend iniciado, acesse:

- **Swagger UI:** `http://localhost:8000/docs`
- **OpenAPI JSON:** `http://localhost:8000/openapi.json`

### Endpoints principais

| Método | Endpoint | Acesso | Descrição |
|---|---|---|---|
| `GET` | `/` | Público | Health check da API. |
| `POST` | `/auth/login` | Público | Autentica administrador e retorna JWT. |
| `GET` | `/events` | Público | Lista eventos ativos e não expirados; aceita `page` e `page_size`. |
| `GET` | `/events/{event_id}` | Público | Consulta detalhes de um evento. |
| `GET` | `/events/favorites` | `X-User-Id` | Lista favoritos associados ao identificador informado. |
| `POST` | `/events/{event_id}/favorite` | `X-User-Id` | Registra um favorito. |
| `DELETE` | `/events/{event_id}/favorite` | `X-User-Id` | Remove um favorito. |
| `POST` | `/events` | JWT de admin | Cria evento manual. |
| `GET` | `/events/admin` | JWT de admin | Lista eventos para o painel administrativo. |
| `PUT` | `/events/{event_id}` | JWT de admin | Atualiza evento. |
| `DELETE` | `/events/{event_id}` | JWT de admin | Exclui evento. |
| `POST` | `/events/cleanup` | JWT de admin | Executa limpeza de eventos expirados. |
| `POST` | `/extraction/run` | JWT de admin | Dispara manualmente um ciclo de extração. |
| `GET` | `/extraction/status` | JWT de admin | Consulta resumo operacional da extração. |
| `GET` | `/extraction/alerts` | JWT de admin | Consulta registros que exigem atenção. |

### Paginação de eventos

`GET /events` aceita `page` (padrão `1`) e `page_size` (padrão `20`, máximo `100`). A resposta segue o formato:

```json
{
  "items": [],
  "page": 1,
  "total_pages": 0
}
```

Os eventos são ordenados por data, hora e identificador para manter uma ordem estável entre páginas. O contrato completo está descrito em [`docs/dev_notes/paginacao-eventos.md`](docs/dev_notes/paginacao-eventos.md).

> [!WARNING]
> Os endpoints de favoritos utilizam atualmente o cabeçalho `X-User-Id`; isso não representa um fluxo de autenticação de aluno equivalente ao JWT administrativo. A integração da experiência de favoritos no frontend deve ser tratada como uma limitação conhecida, e não como autenticação de usuário final pronta para produção.

## Início rápido

### Requisitos

| Ferramenta | Versão de referência | Uso |
|---|---:|---|
| Python | 3.12 | Backend FastAPI. |
| Node.js | 20 ou superior | Frontend Vite. |
| PostgreSQL | 13 ou superior | Banco de dados (Compose utiliza PostgreSQL 16). |
| Docker | Opcional | Subir PostgreSQL localmente e/ou usar os Dockerfiles. |

### 1. Clonar o repositório

```bash
git clone https://github.com/lacavaalex/cin-event-hub.git
cd cin-event-hub
```

### 2. Subir o PostgreSQL para desenvolvimento

Uma opção é executar PostgreSQL em um container:

```bash
docker run --name cin-event-hub-db \
  -e POSTGRES_USER=postgres \
  -e POSTGRES_PASSWORD=dev_local_change_me \
  -e POSTGRES_DB=cin_event_hub \
  -p 5432:5432 \
  -d postgres:16-alpine
```

Aplique o schema a partir da raiz do projeto. Com `psql` instalado:

```bash
psql -h localhost -U postgres -d cin_event_hub \
  -v ON_ERROR_STOP=1 -f database/001_schema.sql
```

Opcionalmente, carregue os eventos de demonstração:

```bash
psql -h localhost -U postgres -d cin_event_hub \
  -v ON_ERROR_STOP=1 -f database/002_seed_eventos.sql
```

### 3. Configurar e iniciar o backend

```bash
cd backend

# Windows PowerShell
Copy-Item .env.example .env

# macOS / Linux
# cp .env.example .env
```

Edite `backend/.env` e configure, no mínimo:

```dotenv
DATABASE_URL=postgresql+psycopg://postgres:dev_local_change_me@localhost:5432/cin_event_hub
SECRET_KEY=COLOQUE_AQUI_UMA_CHAVE_ALEATORIA_COM_PELO_MENOS_32_CARACTERES
```

Uma chave pode ser gerada com:

```bash
python -c "import secrets; print(secrets.token_hex(32))"
```

Crie o ambiente virtual, instale as dependências e inicie a API:

```bash
# Windows PowerShell
py -3.12 -m venv .venv
.\.venv\Scripts\Activate.ps1

# macOS / Linux
# python3.12 -m venv .venv
# source .venv/bin/activate

pip install -r requirements-dev.txt
uvicorn app.main:app --reload
```

Backend disponível em `http://localhost:8000`.

### 4. Configurar e iniciar o frontend

Em outro terminal, a partir da raiz do repositório:

```bash
cd frontend

# Windows PowerShell
Copy-Item .env.example .env

# macOS / Linux
# cp .env.example .env

npm ci
npm run dev
```

Frontend disponível em `http://localhost:5173`.

### 5. Integrações opcionais

A aplicação pode iniciar sem a integração de IA e sem a extração automática, mas essas funções dependem de credenciais próprias:

- **Gmail:** configure OAuth 2.0 no Google Cloud, disponibilize o arquivo de credenciais e o token no ambiente do backend e confirme `GMAIL_CREDENTIALS_FILE`, `GMAIL_TOKEN_FILE` e `GMAIL_QUERY`.
- **OpenRouter:** configure `OPENROUTER_API_KEY`, `OPENROUTER_BASE_URL` e `GEMINI_MODEL` para habilitar o fallback de modelo de linguagem.
- **Agendamento:** `EXTRACTION_ENABLED` controla a extração automática; `EXTRACTION_INTERVAL_MINUTES` define seu intervalo. `CLEANUP_ENABLED`, `CLEANUP_CRON_HOUR` e `CLEANUP_CRON_MINUTE` controlam a limpeza programada.

Consulte os guias de integração na seção [Documentação complementar](#documentação-complementar) antes de configurar contas externas.

> [!CAUTION]
> Nunca versione `backend/.env`, chaves de API, arquivos de credenciais OAuth, tokens do Gmail ou senhas reais. Use apenas valores locais de desenvolvimento e segredos diferentes em homologação e produção.

## Testes e qualidade

### Backend

A partir da pasta `backend/`, com o PostgreSQL de testes configurado:

```bash
pip install -r requirements-dev.txt
python -m pytest
```

### Testes do schema e dos seeds SQL

A partir da raiz do repositório, com PostgreSQL disponível e `DATABASE_ADMIN_URL` configurada conforme a documentação do banco:

```bash
python database/run_tests.py
```

### Frontend

A partir de `frontend/`:

```bash
npm test
npm run lint
npm run build
```

| Verificação | O que cobre |
|---|---|
| Pytest | Serviços, repositórios, rotas, autenticação, extração, validação, duplicatas e minimização de dados. |
| Testes SQL | Schema, constraints, índices e seeds. |
| Node Test Runner | Testes de serviços e componentes selecionados do frontend. |
| ESLint | Análise estática do código JavaScript/React. |
| Vite Build | Geração dos artefatos de produção do frontend. |

## Estrutura do repositório

```text
cin-event-hub/
├── backend/
│   ├── app/
│   │   ├── api/                 # Routers FastAPI: auth, eventos e extração
│   │   ├── core/                # Configuração, dependências e segurança
│   │   ├── database/            # Engine e sessão SQLAlchemy
│   │   ├── models/              # Models ORM
│   │   ├── repositories/        # Consultas e persistência
│   │   ├── schemas/             # Contratos Pydantic
│   │   └── services/            # Regras de negócio e integrações
│   ├── scripts/                 # Scripts operacionais
│   └── tests/                   # Testes automatizados do backend
├── database/
│   ├── 001_schema.sql           # Schema relacional
│   ├── 002_seed_eventos.sql     # Dados de demonstração
│   ├── tests/                   # Testes de schema e seeds
│   └── run_tests.py              # Executor da suíte SQL
├── docs/
│   ├── atas/                    # Atas de reunião
│   ├── backlog/                 # Versões do backlog
│   ├── db/                      # Decisões e migrações do banco
│   ├── dev_notes/               # Notas técnicas de implementação
│   ├── diagramas/               # Diagramas Draw.io e imagens
│   ├── entregas/                # Entregas e apresentações
│   └── sprint_burndowns/        # Acompanhamento das sprints
├── frontend/
│   ├── public/                  # Recursos estáticos
│   └── src/
│       ├── components/          # Componentes reutilizáveis
│       ├── contexts/            # Contextos React
│       ├── hooks/               # Hooks de interface
│       ├── pages/               # Páginas públicas e administrativas
│       ├── routes/               # Proteção e configuração de rotas
│       ├── services/             # Integração com a API
│       └── styles/               # Estilos da aplicação
├── docker-compose.yml
└── README.md
```

## Documentação complementar

O README apresenta a visão geral. Os documentos abaixo aprofundam assuntos específicos para evitar manter duas fontes de verdade sobre o mesmo tema.

| Documento | Conteúdo |
|---|---|
| [Documentação para Contribuidores](docs/Dockerizacao-ApiGemini-deploy/Documentação%20para%20Contribuidores%20-%20CIn%20Event%20Hub.pdf) | Orientações técnicas para desenvolvimento e contribuição. |
| [Documentação técnica — OpenRouter e execução local](docs/Dockerizacao-ApiGemini-deploy/Documentação%20Técnica%20-%20API%20OpenRouter%20e%20Execução%20Local.pdf) | Configuração da integração de IA e execução local. |
| [Migração para PostgreSQL](docs/db/migracao-postgresql.md) | Histórico da migração, mapeamento ORM e execução do backend no PostgreSQL. |
| [Refatoração do banco](docs/db/refatoracao-banco.md) | Decisões do schema, trade-offs, seeds e pendências da evolução do banco. |
| [Minimização de dados (LGPD)](docs/dev_notes/lgpd-minimizacao-dados.md) | Dados persistidos a partir dos e-mails, máscaras e limites da minimização. |
| [Paginação de eventos](docs/dev_notes/paginacao-eventos.md) | Contrato de `GET /events`, ordenação, paginação e testes. |
| [Diagramas C4 e UML](docs/diagramas/) | Diagramas de contexto, contêineres e implantação das entregas anteriores; não são o DER nem o modelo relacional atual. |
| [Backlog](docs/backlog/) | Histórico das versões do backlog. |
| [Entregas e apresentações](docs/entregas/) | Documentos e slides submetidos durante o projeto. |
| [Burndowns das sprints](docs/sprint_burndowns/) | Acompanhamento visual do trabalho ao longo das sprints. |

## Equipe e contribuições

A tabela combina os papéis exercidos no projeto com as entregas identificáveis no histórico de Pull Requests. Os números apontam para PRs que registram o escopo das contribuições; não representam uma métrica de produtividade individual.

| Integrante | Papel no projeto | Principais contribuições registradas |
|---|---|---|
| **Bruno Silva** · [@SilvaaBruno](https://github.com/SilvaaBruno) | **Scrum Master · Gerente de Projeto · Desenvolvedor Full Stack · Engenheiro de Dados** | Organização e acompanhamento do trabalho; implementação inicial de telas de login e criação de eventos; configuração de testes de frontend; schema e seeds SQL; migração do backend para PostgreSQL; paginação da API; minimização de dados pessoais nos logs. PRs: [#2](https://github.com/lacavaalex/cin-event-hub/pull/2), [#3](https://github.com/lacavaalex/cin-event-hub/pull/3), [#9](https://github.com/lacavaalex/cin-event-hub/pull/9), [#10](https://github.com/lacavaalex/cin-event-hub/pull/10), [#17](https://github.com/lacavaalex/cin-event-hub/pull/17), [#18](https://github.com/lacavaalex/cin-event-hub/pull/18), [#19](https://github.com/lacavaalex/cin-event-hub/pull/19), [#20](https://github.com/lacavaalex/cin-event-hub/pull/20), [#21](https://github.com/lacavaalex/cin-event-hub/pull/21). |
| **Alex Lacava** · [@lacavaalex](https://github.com/lacavaalex) | Backend · Integrações · IA | Motor de extração via Gmail, parser heurístico, fallback de IA via OpenRouter, validação autônoma, detecção de lembretes duplicados, prompt de extração e melhorias da experiência pública. PRs: [#11](https://github.com/lacavaalex/cin-event-hub/pull/11), [#13](https://github.com/lacavaalex/cin-event-hub/pull/13), [#15](https://github.com/lacavaalex/cin-event-hub/pull/15), [#27](https://github.com/lacavaalex/cin-event-hub/pull/27), [#28](https://github.com/lacavaalex/cin-event-hub/pull/28), [#33](https://github.com/lacavaalex/cin-event-hub/pull/33). |
| **Albert Santana** · [@albertsantanadev](https://github.com/albertsantanadev) | Desenvolvimento Full Stack · DevOps | Edição e exclusão de eventos, funcionalidades de favoritos e trabalho de conteinerização/deploy e identidade inicial da aplicação. PRs: [#7](https://github.com/lacavaalex/cin-event-hub/pull/7), [#8](https://github.com/lacavaalex/cin-event-hub/pull/8), [#30](https://github.com/lacavaalex/cin-event-hub/pull/30). |
| **Wallyson** · [@ExeWall](https://github.com/ExeWall) | Backend · Segurança · Qualidade | Autenticação JWT e criação de eventos; expiração e limpeza agendada; refatoração da entidade usuário conforme EER; roteiro de testes e padronização do fuso de Recife. PRs: [#4](https://github.com/lacavaalex/cin-event-hub/pull/4), [#16](https://github.com/lacavaalex/cin-event-hub/pull/16), [#23](https://github.com/lacavaalex/cin-event-hub/pull/23), [#29](https://github.com/lacavaalex/cin-event-hub/pull/29), [#31](https://github.com/lacavaalex/cin-event-hub/pull/31). |
| **[@emfs2-byte](https://github.com/emfs2-byte)** | Frontend · UX · Identidade visual | Logout, listagem e detalhes de eventos, busca e paginação, filtros, integração com agenda, painel de status da extração, temas claro/escuro e revisão de identidade visual. PRs: [#6](https://github.com/lacavaalex/cin-event-hub/pull/6), [#12](https://github.com/lacavaalex/cin-event-hub/pull/12), [#14](https://github.com/lacavaalex/cin-event-hub/pull/14), [#22](https://github.com/lacavaalex/cin-event-hub/pull/22), [#32](https://github.com/lacavaalex/cin-event-hub/pull/32), [#34](https://github.com/lacavaalex/cin-event-hub/pull/34). |
| **José Romildo** · [@joseromildo0](https://github.com/joseromildo0) | Banco de Dados · Modelagem Relacional | Trabalho de modelagem do banco, schema relacional, seeds e integração entre schema e models do backend, registrado no histórico da branch de integração do banco. PR: [#25](https://github.com/lacavaalex/cin-event-hub/pull/25). |

> **Rastreabilidade:** os papéis de Scrum Master e Gerente de Projeto foram informados pela equipe; as entregas técnicas foram resumidas a partir das descrições de PRs e branches. A presença de um PR nesta tabela registra uma contribuição, mas não significa, por si só, que ele esteja integrado à `develop` — confira o status no GitHub antes de usar a lista como relatório de merges.

## Decisões e limitações conhecidas

- **Monólito modular:** a API, as regras de negócio e os jobs ficam no mesmo serviço FastAPI; o projeto não foi dividido em microserviços.
- **PostgreSQL como banco principal:** o schema SQL versionado define as tabelas e restrições centrais; o SQLAlchemy mapeia esse modelo para o backend.
- **Parser primeiro, IA como fallback:** mantém um caminho determinístico simples para e-mails estruturados e utiliza o modelo de linguagem quando a interpretação convencional não é suficiente.
- **Validação antes de publicar:** respostas do parser ou da IA passam por validação e por verificação de duplicidade antes da criação de um evento.
- **Minimização nos logs:** remetente é reduzido ao domínio e dados pessoais identificados em conteúdo de log são mascarados. Isso não equivale a uma auditoria jurídica ou certificação de conformidade com a LGPD.
- **Favoritos em evolução:** o backend possui endpoints de favoritos, mas o frontend atual ainda não oferece uma jornada completa com identidade de usuário autenticada. Consulte o aviso na seção de API.
- **Segurança de produção:** antes de uma implantação pública, revisar CORS, gestão de segredos, credenciais OAuth, política de autenticação de usuários finais, observabilidade e controles operacionais.

---

<div align="center">

**CIn Event Hub** · IESI 2026.2 · CIn-UFPE

*Tecnologia para aproximar a comunidade acadêmica das oportunidades que acontecem no CIn.*

[Repositório](https://github.com/lacavaalex/cin-event-hub) · [Issues](https://github.com/lacavaalex/cin-event-hub/issues) · [Pull Requests](https://github.com/lacavaalex/cin-event-hub/pulls)

</div>
