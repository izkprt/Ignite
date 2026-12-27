# ⚡ Ignite — Gestão de Carteiras & Rebalanceamento Inteligente / Smart Portfolio Management & Rebalancing

> [!WARNING]
> **Projeto sem manutenção desde dezembro de 2026.** Não haverá novas versões nem correções de segurança, e issues e PRs não serão respondidos.
> A licença MIT permite fazer um fork e continuar. Se for usar, atualize as dependências antes.
>
> ***Unmaintained since December 2026.** There will be no new versions or security fixes, and issues and pull requests will not be answered.
> The MIT licence lets you fork it and carry on. If you use it, update the dependencies first.*

> **[English](#-overview-en)** | **[Português](#-visão-geral-do-projeto)**
> 
> **Ignite** é um sistema de alta precisão para gestão de carteiras de investimentos, rebalanceamento automático com **Algoritmo Greedy**, análise fundamentalista (**Nota Ignite / Diagrama AUVP**), simulação de aportes, cálculo de rendimentos de renda fixa com deduções fiscais/feriados, acompanhamento de proventos e evolução patrimonial.
> 
> *Ignite is a high-precision investment portfolio management system featuring automated rebalancing with **Greedy Algorithm**, fundamentalist scoring, contribution simulation, Brazilian CDI fixed-income calculations, and dividend tracking.*
> 
> Built with **Next.js 16 (App Router + Turbopack)**, **Prisma ORM (PostgreSQL)**, **NextAuth.js v5**, **TailwindCSS v4**, and **Docker**.

---

## 🚀 Início rápido / Quick start

Requisitos / *Requirements*: **Node.js 24**, **Docker** (com Compose / *with Compose*), **Git**.

```bash
git clone https://github.com/izkprt/Ignite.git
cd Ignite
npm install
cp .env.example .env         # preencha AUTH_SECRET / fill in AUTH_SECRET (openssl rand -base64 32)
docker compose up -d db      # PostgreSQL
npx prisma db push           # cria as tabelas / creates the tables
npm run dev
```

Abra / *Open* **http://localhost:3000** e crie uma conta em / *and sign up at* `/register`. O login com Google é opcional / *Google login is optional*.

| Quero... / *I want to...* | Veja / *See* |
|---|---|
| Usar ou hospedar / *use or self-host* | [Execução / Running it](#6-instruções-de-inicialização-e-execução) |
| Continuar o projeto no meu fork / *carry on in my own fork* | [CONTRIBUTING.md](CONTRIBUTING.md) |
| Entender a API / *read the API spec* | [openapi.yaml](openapi.yaml) |

---

## 📑 Sumário

- [1. Visão Geral do Projeto](#1-visão-geral-do-projeto)
- [2. Arquitetura e Modelagem de Dados](#2-arquitetura-e-modelagem-de-dados)
- [3. Guia de Variáveis de Ambiente (.env)](#3-guia-de-variáveis-de-ambiente-env)
- [4. Regras de Negócio e Fórmulas Financeiras](#4-regras-de-negócio-e-fórmulas-financeiras)
  - [4.1. Preço Médio Ponderado (PM)](#41-preço-médio-ponderado-pm)
  - [4.2. Valor de Mercado e Lucro/Prejuízo](#42-valor-de-mercado-e-lucroprejuízo)
  - [4.3. Rebalanceamento e Alocação Ideal](#43-rebalanceamento-e-alocação-ideal)
  - [4.4. Simulação de Aporte (Algoritmo Greedy)](#44-simulação-de-aporte-algoritmo-greedy)
  - [4.5. Número Mágico (FIIs e REITs)](#45-número-mágico-fiis-e-reits)
  - [4.6. Rendimento Pro-Rata Diário do CDI (Renda Fixa)](#46-rendimento-pro-rata-diário-do-cdi-renda-fixa)
  - [4.7. Nota Ignite & Checklist Fundamentalista (0 a 10)](#47-nota-ignite--checklist-fundamentalista-0-a-10)
  - [4.8. Calculadora de Perfil de Investidor (Suitability)](#48-calculadora-de-perfil-de-investidor-suitability)
- [5. Recursos e Funcionalidades do Sistema](#5-recursos-e-funcionalidades-do-sistema)
  - [5.1. 📊 Rebalanceamento & Painel de Ativos](#51--rebalanceamento--painel-de-ativos)
  - [5.2. 🏆 Gestão de Critérios (Nota Ignite)](#52--gestão-de-critérios-nota-ignite)
  - [5.3. 💰 Extrato e Gráficos de Proventos](#53--extrato-e-gráficos-de-proventos)
  - [5.4. ❓ Central de Ajuda & FAQ Integrado](#54--central-de-ajuda--faq-integrado)
  - [5.5. 🎯 Perfil de Investidor (Suitability)](#55--perfil-de-investidor-suitability)
  - [5.6. 🖼️ Customização de Avatar e Conta de Usuário](#56-️-customização-de-avatar-e-conta-de-usuário)
  - [5.7. 🧪 Script de Validação da Carteira](#57--script-de-validação-da-carteira)
- [6. Instruções de Inicialização e Execução](#6-instruções-de-inicialização-e-execução)
  - [6.1. Desenvolvimento Local com Docker Compose](#61-desenvolvimento-local-com-docker-compose)
  - [6.2. Permissão de Scripts de Instalação (npm allowScripts)](#62-permissão-de-scripts-de-instalação-npm-allowscripts)
  - [6.3. Build de Produção Standalone](#63-build-de-produção-standalone)
- [7. API REST & Especificação OpenAPI 3.0](#7-api-rest--especificação-openapi-30)
- [8. Testes, Engenharia e Integração Contínua (CI/CD)](#8-testes-engenharia-e-integração-contínua-cicd)
- [9. Stack Tecnológica](#9-stack-tecnológica)

---

## 1. Visão Geral do Projeto

### O Problema
Investidores que adotam a estratégia de **Asset Allocation** (Alocação de Ativos) precisam controlar a proporção do seu patrimônio distribuída entre diferentes classes (Ações Nacionais, Ações Internacionais, FIIs, REITs, Criptomoedas, Renda Fixa e Renda Fixa Internacional). À medida que o mercado oscila, a carteira desvia das metas definidas e exige rebalanceamento constante.

Fazer essa gestão manual em planilhas gera erros de cálculo, consome tempo e dificulta a avaliação qualitativa dos ativos.

### A Solução
O **Ignite** é uma plataforma web completa que automatiza todo esse ciclo com rigor matemático e interface intuitiva:

- **7 Classes de Ativos**: `ACOES_NACIONAIS`, `ACOES_INTERNACIONAIS`, `FIIS`, `REITS`, `CRIPTO`, `RENDA_FIXA` e `RENDA_FIXA_INTERNACIONAL`.
- **Cálculo Automático**: Preço Médio Ponderado, Valor de Mercado, Lucro/Prejuízo e Rentabilidade Percentual em tempo real.
- **Motor de Rebalanceamento**: Identifica desvios entre `% Atual` e `% Ideal` em nível de classe e em nível de ativo individual.
- **Simulador Inteligente de Aporte (Algoritmo Greedy)**: Distribui qualquer valor financeiro em R$ de forma otimizada para os ativos mais defasados, oferecendo presets rápidos (+R$ 500, +R$ 1.000, +R$ 2.000, +R$ 5.000) e registro instantâneo de ordens.
- **Nota Ignite (Critérios Fundamentalistas / Diagrama AUVP)**: Atribui notas de 0 a 10 para cada ativo com base em um questionário customizável e ponderado pelo próprio investidor.
- **Número Mágico (FIIs e REITs)**: Calcula a quantidade de cotas necessárias para que os proventos mensais financiem automaticamente a compra de uma nova cota.
- **Rendimento Pro-Rata do CDI (Renda Fixa)**: Calcula os rendimentos de CDBs/LCIs/LCAs considerando a taxa CDI oficial do Banco Central (SGS/BCB) e deduzindo feriados nacionais brasileiros.
- **Cotações em Tempo Real**: Conexão nativa com B3 e bolsas internacionais via Brapi.dev e Yahoo Finance (com cache de 30s).
- **Extrato & Gráfico de Proventos**: Acompanhamento mensal de Dividendos, JCP e Rendimentos.
- **Calculadora de Perfil de Investidor (Suitability)**: Sugere metas de alocação alinhadas com a idade e tolerância a risco do usuário.
- **Central de Ajuda (FAQ)**: Documentação interativa embarcada no painel explicando regras de imposto, cálculo do número mágico e rebalanceamento.
- **Autenticação Flexível (NextAuth v5)**: Suporte a Login tradicional (E-mail/Senha hash bcrypt) e Login Social (Google OAuth 2.0).

---

## 🌐 Overview (EN)

### The Problem
Investors following an **Asset Allocation** strategy need to maintain target percentages across multiple asset classes (Domestic Stocks, International Stocks, Real Estate Trusts / REITs, Crypto, Fixed Income). Market fluctuations cause portfolios to drift away from target allocations, requiring periodic rebalancing.

### The Solution
**Ignite** is a full-featured web application that automates this workflow with mathematical precision:
- **7 Asset Classes**: Domestic & International Equities, Real Estate Trusts (FIIs/REITs), Crypto, and Fixed Income.
- **Smart Rebalancing Engine**: Uses a **Greedy Algorithm** to allocate new contributions to the most underweight assets.
- **Fundamentalist Scoring (Ignite Score)**: Custom weighted checklists (0-10) for evaluating asset quality.
- **Fixed Income Yield Calculation**: Pro-rata daily yield based on official Brazilian Central Bank (CDI) rates, accounting for Brazilian holidays.
- **Real-Time Quotes**: B3 & global market prices via Brapi.dev and Yahoo Finance.
- **Magic Number Calculation**: Determines exact shares needed for dividend reinvestment loops.
- **Comprehensive Testing & Security**: 200+ unit tests with Vitest, E2E tests with Playwright, and PostgreSQL in Docker.

---

## 2. Arquitetura e Modelagem de Dados

O banco de dados utiliza **PostgreSQL** gerenciado com tipagem estrita via **Prisma ORM**. O esquema completo está definido em [`prisma/schema.prisma`](prisma/schema.prisma).

### Diagrama Entidade-Relacionamento (ER)

```
┌─────────────────────────┐
│          User           │
│─────────────────────────│
│ id (cuid, PK)           │
│ name, email, image      │
│ password (hash bcrypt)  │
│ emailVerified           │
│ createdAt, updatedAt    │
│─────────────────────────│
│ ← Account[]             │
│ ← Session[]             │
│ ← Ativo[]               │
│ ← HistoricoPatrimonio[] │
│ ← MetaClasse[]          │
│ ← Question[]            │
└──────┬───┬──────┬───────┘
       │   │      │
       │   │      └──────────────────────────┐
       │   └────────────────────────┐        │
       ▼                            ▼        ▼
┌──────────────┐         ┌───────────────┐ ┌────────────────────┐
│   Account    │         │  MetaClasse   │ │      Question      │
│──────────────│         │───────────────│ │────────────────────│
│ id (cuid, PK)│         │ userId (FK)   │ │ id (uuid, PK)      │
│ userId (FK)  │         │ classe (ENUM) │ │ userId (FK)        │
│ provider...  │         │ percentual... │ │ criterio, pergunta │
└──────────────┘         └───────────────┘ │ peso, isDefault    │
                                           └─────────┬──────────┘
                                                     │
                                                     ▼
┌───────────────────────────┐             ┌─────────────────────┐
│           Ativo           │             │ AssetQuestionAnswer │
│───────────────────────────│             │─────────────────────│
│ id (uuid, PK)             │             │ id (uuid, PK)       │
│ userId (FK)               │             │ ativoId (FK)        │
│ simbolo, nome, classe...  │             │ questionId (FK)     │
│ percentualIdeal, nota     │             │ answer (BOOLEAN)    │
│ precoAtual                │             └─────────────────────┘
│───────────────────────────│
│ ← Transacao[]             │
│ ← Provento[]              │
│ ← AssetQuestionAnswer[]   │
└──────┬──────────────┬─────┘
       │              │
       ▼              ▼
┌──────────────┐ ┌──────────────┐
│  Transacao   │ │   Provento   │
│──────────────│ │──────────────│
│ id (uuid, PK)│ │ id (uuid, PK)│
│ ativoId (FK) │ │ ativoId (FK) │
│ tipo, qtd    │ │ tipo, data   │
│ precoUnitario│ │ valorTotal   │
└──────────────┘ └──────────────┘
```

---

## 3. Guia de Variáveis de Ambiente (.env)

Copie o arquivo [`.env.example`](.env.example) para `.env` e preencha as variáveis de ambiente:

```env
# Conexão com o PostgreSQL
DATABASE_URL="postgresql://admin:adminpassword@localhost:5432/app_db?schema=public"

# Segredo de Autenticação (NextAuth v5 / Auth.js)
# Gerar com: openssl rand -base64 32
AUTH_SECRET="sua_chave_secreta_super_segura"

# Credenciais OAuth Google (Opcional)
GOOGLE_CLIENT_ID="seu_client_id_google"
GOOGLE_CLIENT_SECRET="seu_client_secret_google"
```

---

## 4. Regras de Negócio e Fórmulas Financeiras

### 4.1. Preço Médio Ponderado (PM)
Atualizado automaticamente a cada nova transação de compra:

$$\text{PM} = \frac{\sum (\text{Qtd}_{\text{compra}} \times \text{Preço}_{\text{compra}})}{\sum \text{Qtd}_{\text{compra}}}$$

### 4.2. Valor de Mercado e Lucro/Prejuízo
$$\text{Valor de Mercado} = \text{Quantidade Atual} \times \text{Preço Atual}$$
$$\text{Lucro/Prejuízo (R\$)} = \text{Valor de Mercado} - \text{Total Investido}$$

### 4.3. Rebalanceamento e Alocação Ideal
Calcula a necessidade de aporte para atingir o percentual ideal desejado:

$$\text{Valor Ideal (R\$)} = \text{Patrimônio Total} \times \left( \frac{\text{Meta Ideal \%}}{100} \right)$$
$$\text{Necessidade de Aporte (R\$)} = \max\left(0,\, \text{Valor Ideal (R\$)} - \text{Valor de Mercado Atual}\right)$$

### 4.4. Simulação de Aporte (Algoritmo Greedy)
O simulador analisa os desvios entre a alocação atual e a ideal. A cada iteração, ele aloca uma fração do valor disponível no ativo com a maior diferença proporcional negativa, garantindo máxima aderência ao objetivo final do investidor.

### 4.5. Número Mágico (FIIs e REITs)
Quantidade de cotas necessárias para comprar uma nova cota com o dividendo recebido:

$$\text{Número Mágico} = \left\lceil \frac{\text{Preço Atual da Cota}}{\text{Último Provento por Cota}} \right\rceil$$

### 4.6. Rendimento Pro-Rata Diário do CDI (Renda Fixa)
Calculado com base nos dias úteis decorridos, desconsiderando fins de semana e feriados nacionais fixos brasileiros:

$$\text{Taxa Diária} = (1 + \text{CDI}_{\text{anual}})^{\frac{1}{252}} - 1$$
$$\text{Rendimento} = \text{Valor Investido} \times (1 + \text{Taxa Diária} \times \text{Rentabilidade \%})^{\text{Dias Úteis}}$$

### 4.7. Nota Ignite & Checklist Fundamentalista (0 a 10)
Calculada dinamicamente no servidor com base nas respostas do checklist qualitativo do ativo:

$$\text{Nota} = \left( \frac{\sum_{\text{critérios com resposta 'Sim'}} \text{peso}_i}{\sum_{\text{todos os critérios}} \text{peso}_i} \right) \times 10$$

### 4.8. Calculadora de Perfil de Investidor (Suitability)
Determina o perfil (Conservador, Moderado, Arrojado) considerando pontuação de risco e idade, sugerindo metas padrão por classe:
- **Conservador**: Foco em Renda Fixa (60%+) e FIIs.
- **Moderado**: Distribuição equilibrada entre Renda Fixa, Ações e FIIs.
- **Arrojado**: Maior alocação em Ações Nacionais/Internacionais e Cripto.

---

## 5. Recursos e Funcionalidades do Sistema

### 5.1. 📊 Rebalanceamento & Painel de Ativos
- Visão geral da carteira por classes de ativos com barra de navegação interativa.
- Tabelas detalhadas com busca por ticker/nome, filtro por classe e ordenação.
- Modal de inclusão e edição de ativos com busca integrada de tickers da B3.
- Registro de transações (Compra e Venda) com recálculo imediato do Preço Médio.

### 5.2. 🏆 Gestão de Critérios (Nota Ignite)
- Tela dedicada em `/dashboard?tab=questions` (`QuestionManagementView.tsx`).
- Criação e personalização de perguntas de análise fundamentalista (ex: ROE, Margem Líquida, Governança).
- Atribuição de pesos para ponderação do cálculo da Nota Ignite (0 a 10).
- Recurso de **Restaurar Padrões** via `/api/questions/reset`.

### 5.3. 💰 Extrato e Gráficos de Proventos
- Tela de proventos em `/dashboard?tab=proventos` (`ProventosView.tsx`).
- Registro manual de proventos por tipo (Dividendo, JCP, Rendimento).
- Gráfico mensal empilhado para acompanhar o crescimento passivo dos dividendos.

### 5.4. ❓ Central de Ajuda & FAQ Integrado
- Tela em `/dashboard?tab=faq` (`FaqView.tsx`).
- Explicações claras e organizadas em sanfonas (accordions) sobre:
  - Como funciona o algoritmo de rebalanceamento.
  - Regras de tributação e isenção de R$ 20 mil para vendas de Ações.
  - Como é calculado o Número Mágico em FIIs.
  - Como cadastrar ativos e interpretar a Nota Ignite.

### 5.5. 🎯 Perfil de Investidor (Suitability)
- Modal acessível no cabeçalho da carteira (`InvestorProfileModal.tsx`).
- Questionário de tolerância a risco e idade.
- Botão para **Aplicar Sugestão de Alocação** diretamente nas metas da carteira.

### 5.6. 🖼️ Customização de Avatar e Conta de Usuário
- Modal de foto de perfil (`UserAvatarModal.tsx`).
- Suporte a URL externa de imagem ou upload via Base64.
- API dedicada de atualização em `/api/user/avatar`.

### 5.7. 🧪 Script de Validação da Carteira
- Executável de linha de comando em [`scripts/validate-carteira.ts`](scripts/validate-carteira.ts).
- Testa sanidade matemática, arredondamentos e motores de cálculo com:
  ```bash
  npm run validate:carteira
  ```

---

## 6. Instruções de Inicialização e Execução

### 6.1. Desenvolvimento Local com Docker Compose

```bash
# 1. Clonar o repositório
git clone https://github.com/izkprt/Ignite.git
cd Ignite

# 2. Instalar as dependências e configurar o ambiente (preencha AUTH_SECRET no .env)
npm install
cp .env.example .env

# 3. Subir o banco de dados PostgreSQL no Docker
docker compose up -d db

# 4. Aprovar os scripts de pós-instalação nativos do Prisma e esbuild
npm install-scripts approve @prisma/client @prisma/engines prisma esbuild unrs-resolver

# 5. Sincronizar o schema do banco de dados e gerar o Prisma Client
npx prisma db push

# 6. Iniciar o servidor de desenvolvimento
npm run dev
```

A aplicação estará disponível em: **[http://localhost:3000](http://localhost:3000)**

### 6.2. Permissão de Scripts de Instalação (npm allowScripts)
O projeto utiliza a flag `allowScripts` no `package.json` para garantir segurança nos pacotes instalados. Para verificar ou aprovar permissões:

```bash
# Listar pacotes com scripts bloqueados/aprovados
npm install-scripts ls

# Aprovar pacotes confiáveis
npm install-scripts approve @prisma/client @prisma/engines prisma esbuild unrs-resolver
```

### 6.3. Build de Produção Standalone
O [`Dockerfile`](Dockerfile) utiliza a técnica **Multi-Stage Build** com `output: 'standalone'`, gerando uma imagem de produção ultra-leve (~150MB).

```bash
# Gerar build standalone localmente
npm run build

# Ou rodar a aplicação inteira via Docker Compose (defina AUTH_SECRET no .env antes)
docker compose up -d --build

# Na primeira vez, criar as tabelas (o container do app não faz isso)
npx prisma db push
```

---

## 7. API REST & Especificação OpenAPI 3.0

Todas as rotas da API REST do Ignite estão documentadas no padrão **OpenAPI 3.0 / Swagger** no arquivo [`openapi.yaml`](openapi.yaml).

Endpoints principais:
- `GET /api/portfolio` - Dados consolidados da carteira e alocação.
- `GET /api/ativos` | `POST /api/ativos` - Listagem e cadastro de ativos.
- `GET /api/ativos/search?q=ITUB4` - Consulta de cotação em tempo real.
- `GET /api/ativos/fundamentalist?ticker=ITUB4` - Indicadores fundamentalistas.
- `GET /api/proventos` | `POST /api/proventos` - Gestão de proventos.
- `GET /api/questions` | `POST /api/questions/reset` - Gestão de critérios da Nota Ignite.
- `GET /api/cdi` - Taxa CDI em tempo real via Banco Central.

---

## 8. Testes, Engenharia e Integração Contínua (CI/CD)

- **Precisão Financeira**: Uso de `Decimal.js` e tipos `@db.Decimal` no Prisma para evitar erros de ponto flutuante.
- **Otimização no React**: Componentes pesados usam `useMemo`, `useCallback` e `next/dynamic` para code-splitting.
- **Suíte de Testes Unitários (Vitest)**:
  ```bash
  # Rodar todos os testes unitários (55 arquivos, 204 testes)
  npm test
  ```
- **Testes End-to-End (Playwright)**:
  ```bash
  # Executar suíte E2E
  npm run test:e2e
  ```
- **Esteira de CI/CD (GitHub Actions)**:
  O fluxo [`ci.yml`](.github/workflows/ci.yml) executa automaticamente a cada push ou PR:
  1. `lint`: Instalação e verificação com ESLint (`npm run lint`).
  2. `test`: Testes unitários no Vitest com relatório de cobertura.
  3. `build`: Validação da compilação do Next.js.
  4. `e2e`: Testes End-to-End rodando Playwright em um container com PostgreSQL real.

---

## 9. Stack Tecnológica

| Camada | Tecnologia | Versão |
|---|---|---|
| **Framework** | Next.js (App Router + Turbopack) | 16.2.x |
| **Linguagem** | TypeScript | 5.x |
| **Interface (UI)** | React 19 + TailwindCSS v4 | 19.2.4 / 4.x |
| **Ícones & Design** | Lucide React + Next-Themes (Dark Mode) | 1.25.x |
| **Banco de Dados** | PostgreSQL | 15 (Alpine) |
| **ORM** | Prisma Client & Prisma CLI | 5.22.0 |
| **Autenticação** | NextAuth v5 (Auth.js) | 5.0.0-beta.32 |
| **Gráficos** | Recharts | 3.9.2 |
| **Precisão Decimal** | Decimal.js | 10.6.x |
| **Validação de Schemas** | Zod | 4.4.x |
| **Testes Unitários** | Vitest + `vitest-mock-extended` | 4.1.10 |
| **Testes E2E** | Playwright | 1.61.1 |
| **Containerização** | Docker & Docker Compose | Multi-Stage Standalone |

---

<p align="center">
  <sub>⚡ <strong>Ignite</strong> — Documentação Técnica do Projeto.</sub>
</p>
