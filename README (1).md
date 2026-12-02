# Sistema de Consulta de Servidores do Poder Executivo Federal

Aplicação Full Stack modularizada em **Docker** para consulta otimizada de servidores **Ativos** e **Aposentados** do Poder Executivo Federal (`dados.gov.br`), desenvolvida como trabalho do 3º Bimestre.

---

## Equipe de Desenvolvimento

| Nome do Integrante | Matrícula | Papel no Projeto |
| :--- | :---: | :--- |
| **Pedro Henrique Cardoso** | `169618` | Engenharia de Dados, Modelagem PostgreSQL (`pg_trgm`) e Pipeline ETL |
| **Carlos Mourão** | `171075` | Líder Técnico, Arquitetura Docker, Backend Flask + WSGI Gunicorn e Segurança |
| **João Vitor** | `171077` | Front-end Web (HTML/CSS/JS + Nginx), App Desktop (Tkinter) e Testes de Sobrecarga |

*(Veja também o arquivo [`INTEGRANTES.txt`](INTEGRANTES.txt)).*

---

## Estrutura do Projeto

```text
projeto/
├── docker-compose.yml          # Orquestração dos 3 contêineres (db-server, backend, frontend)
├── db/                         # Contêiner db-server (PostgreSQL 16 + pg_trgm)
│   ├── Dockerfile
│   ├── init/
│   │   ├── 01_schema.sql       # Tabelas normalizadas + Índices B-Tree e GIN (trigramas)
│   │   └── 02_usuario_api.sh   # Role somente-leitura (api_leitura) com statement_timeout=5s
│   └── dados/                  # Pasta para os CSVs do dados.gov.br (Aposentados / Carreiras)
├── backend/                    # Contêiner backend (Python 3.12 + Flask + WSGI Gunicorn gthread)
│   ├── Dockerfile
│   ├── entrypoint.sh
│   ├── gunicorn.conf.py
│   ├── requirements.txt
│   ├── app/                    # API REST (/api/servidores, validação anti-SQLi, proteção)
│   ├── etl/                    # Importador automático CSV/ZIP -> PostgreSQL (COPY)
│   ├── scripts/
│   │   └── teste_sobrecarga.py # Teste de estresse paralelo na API
│   └── tests/                  # 33 testes unitários (validação, ETL e endpoints)
├── frontend/                   # Contêiner frontend (Nginx + HTML5/CSS3/JS)
│   ├── Dockerfile
│   ├── nginx.conf              # Servidor estático + Proxy Reverso /api + Rate Limit
│   └── site/
│       ├── index.html
│       ├── css/estilo.css
│       └── js/app.js
└── desktop/                    # Adicional: Aplicação Desktop nativa sem Docker (Python/Tkinter)
    ├── app_desktop.py
    └── LEIA-ME.md
```

---

## Como Executar (Docker Compose)

A partir da pasta `projeto/`, execute:

```bash
cd projeto
docker compose up --build
```

Após a inicialização automática dos 3 contêineres:
- **Aplicação Web (Front-end)**: [http://localhost:8080](http://localhost:8080)
- **API Flask + Gunicorn (Back-end)**: [http://localhost:5000/api/saude](http://localhost:5000/api/saude)
- **PostgreSQL (`db-server`)**: `localhost:5432` (banco `servidores`)

> **Nota sobre a Base de Dados**: Coloque os arquivos `.csv` ou `.zip` baixados do Portal Brasileiro de Dados Abertos (`dados.gov.br`) em `projeto/db/dados/`. Caso a pasta esteja vazia na primeira execução **local** (Docker Compose), o ETL gera automaticamente uma amostra fictícia de 20.000 servidores, apenas para testes imediatos. Essa amostra **nunca** é gerada quando a variável `DATABASE_URL` está definida (deploy), para que o banco de produção contenha somente dados reais.

---

## Exemplos de Endpoints da API

- **Busca por nome exato**: `GET /api/servidores?nome=MARIA DA SILVA`
- **Busca por similaridade (com limite)**: `GET /api/servidores?similar=%MARIA%SILVA%&limit=100`
- **Busca por cargo/profissão**: `GET /api/servidores?cargo=PROFESSOR`
- **Busca por estado (UF)**: `GET /api/servidores?uf=DF`
- **Busca por instituição/órgão**: `GET /api/servidores?orgao=MINISTERIO DA SAUDE`
- **Busca combinada avançada**: `GET /api/servidores?nome=ANA&cargo=MEDICO&uf=SP&situacao=ATIVO&pagina=1&por_pagina=20`

---

## Como Executar os Testes e o App Desktop

```bash
# Testes unitários do Backend (33 testes)
cd projeto/backend
python -m unittest discover -s tests -v

# Teste de sobrecarga paralela (Requisito 7)
python scripts/teste_sobrecarga.py http://localhost:5000 32 160

# Aplicação Desktop (Adicional - sem Docker)
python ../desktop/app_desktop.py
```

---

## Deploy (Render + Neon) — Trabalho do 4º Bimestre

> **Autoria:** o deploy descrito nesta seção (Neon, Render e carga dos dados reais) é um trabalho **individual** de João Vitor Pereira (matrícula `171077`). A tabela da equipe acima se refere ao desenvolvimento original do projeto, feito em grupo no 3º bimestre.

A aplicação publicada usa o **Render** para executar o backend e o **Neon** para hospedar o PostgreSQL.

- **Aplicação pública:** https://servidores-federais.onrender.com
- **Estado da API:** https://servidores-federais.onrender.com/api/saude (o campo `dados_ficticios` deve ser `false`)

### Como as peças se ligam

```text
GitHub (este repositório) -> Render (build Docker + Gunicorn/Flask) -> Neon (PostgreSQL)
                                          ^
                                variável DATABASE_URL
```

O Flask serve o front-end (`projeto/backend/static/`) e a API no mesmo endereço, então o Render precisa de **um único serviço**. Já o banco fica no Neon e é acessado apenas pela variável de ambiente `DATABASE_URL`, cadastrada no painel do Render. **Nenhuma credencial está neste repositório.**

### Configuração do serviço no Render

| Campo | Valor |
| :--- | :--- |
| Tipo / linguagem | Web Service / Docker |
| Dockerfile Path | `projeto/backend/Dockerfile` |
| Docker Build Context Directory | `projeto/backend` |
| Health Check Path | `/api/saude` |
| Plano | Free |

Variáveis de ambiente (valores sensíveis omitidos):

| Variável | Valor | Para quê |
| :--- | :--- | :--- |
| `DATABASE_URL` | *(string de conexão do Neon)* | Conexão com o PostgreSQL |
| `DATABASE_URL_LEITURA` | *(string do papel `api_leitura`)* | Conexão **somente leitura** usada pela API |
| `PULAR_ETL` | `1` | Não reimportar dados a cada deploy |
| `GUNICORN_WORKERS` | `2` | Cabe nos 512 MB do plano gratuito |
| `MAX_BUSCAS_SIMULTANEAS` | `6` | Limite de buscas simultâneas por worker |

### Configuração do banco no Neon

1. Criar o projeto no Neon (PostgreSQL) e abrir o **SQL Editor**.
2. Executar o conteúdo de `projeto/db/init/01_schema.sql` (tabelas, índices GIN com `pg_trgm` e a view `vw_servidor`).
3. Usar a string de conexão **direta** (sem pooler), terminada em `?sslmode=require`.
4. Criar o papel somente leitura usado pela API (a senha é gerada pelo próprio autor e não fica no repositório):

```sql
CREATE ROLE api_leitura LOGIN PASSWORD '<senha forte>';
GRANT USAGE ON SCHEMA public TO api_leitura;
GRANT SELECT ON ALL TABLES IN SCHEMA public TO api_leitura;
ALTER ROLE api_leitura SET statement_timeout = '5s';
```

### Segurança do banco no deploy

A API conecta ao Neon com o papel **`api_leitura`** (variável `DATABASE_URL_LEITURA`), que só pode consultar dados. O papel do projeto (`neondb_owner`, variável `DATABASE_URL`) é usado apenas na carga dos dados (ETL) e na verificação de disponibilidade do banco ao iniciar o serviço. Isso reproduz, no Neon, o princípio do menor privilégio do ambiente com Docker Compose.

Verificação feita no SQL Editor do Neon:

```sql
select has_table_privilege('api_leitura','servidor','SELECT') as pode_ler,
       has_table_privilege('api_leitura','servidor','DELETE') as pode_apagar,
       has_table_privilege('api_leitura','servidor','UPDATE') as pode_alterar;
-- resultado: true | false | false
```

Com o site em uso, a consulta em `pg_stat_activity` mostra as conexões da aplicação (`application_name = api`) feitas pelo usuário `api_leitura`.

### Carga dos dados reais

A carga foi feita uma única vez, a partir do computador local, apontando o ETL para o Neon:

```powershell
$env:DATABASE_URL  = "<string do Neon>"
$env:PASTA_DADOS   = "C:\caminho\dados_etl"   # somente os 2 CSVs
$env:LIMITE_LINHAS = "300000"                  # limite por arquivo (plano gratuito)
py -m etl.importar
```

Foram usados os arquivos SIAPE de setembro/2026 (servidores ativos e aposentados), com 300.000 registros de cada um. O banco guarda apenas o CPF **mascarado**.

### Limitações conhecidas

- Os dados de aposentados não trazem UF, e parte dos ativos também não informa; por isso o filtro por UF só encontra registros que possuem esse campo.
- No plano gratuito do Render o serviço hiberna após 15 minutos sem acesso, e o primeiro acesso depois disso pode levar cerca de 1 minuto.

---

## Documentação Adicional

- [`INTEGRANTES.txt`](INTEGRANTES.txt): Identificação completa dos integrantes da equipe e respectivas matrículas.
- [`RELATORIO_FINAL.md`](RELATORIO_FINAL.md): Relatório ágil completo (divisão de tarefas da equipe, Sprints, gráfico de Burndown, arquitetura, pontos fortes/fracos e limitações).
- [`REGISTRO_DE_ERROS.md`](REGISTRO_DE_ERROS.md): Catálogo detalhado de todos os erros encontrados e resolvidos durante o desenvolvimento (incluindo `ERR-013` sobre interpolação de crases no PowerShell).
