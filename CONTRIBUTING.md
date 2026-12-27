# ⚡ Contributing to Ignite / Contribuindo com o Ignite

> [!WARNING]
> **Projeto sem manutenção:** issues e PRs não serão respondidos. Este guia fica para quem quiser continuar em um fork.
>
> ***Unmaintained:** issues and pull requests will not be answered. This guide stays for anyone carrying on in a fork.*

> **[English](#english)** | **[Português](#português)**

---

<a name="english"></a>
## 🌐 English Guide

First of all, thank you for your interest in contributing to **Ignite**! 🎉  
Whether you're a beginner or an experienced developer, all contributions (from bug reports to major refactorings) are warmly welcomed.

Please read the guidelines below to ensure a smooth and organized workflow.

### 🚀 How to Contribute

#### 1. Found a Bug?
- Check existing **Issues** to see if it has already been reported.
- If not, open a new Issue using the **Bug Report** template with:
  - Step-by-step instructions to reproduce the bug.
  - Expected vs. actual behavior.
  - Screenshots or terminal logs (if applicable).

#### 2. Suggesting a Feature?
- Open an Issue using the **Feature Request** template (`enhancement` label).
- Explain the use case clearly and how it benefits Ignite users.

#### 3. Submitting Code (Pull Request)?

##### Local Setup Steps:
1. **Fork** the repository to your GitHub account.
2. **Clone** your fork locally:
   ```bash
   git clone https://github.com/YOUR-USERNAME/Ignite.git
   cd Ignite
   ```
3. **Install dependencies**:
   ```bash
   npm install
   ```
4. **Setup environment variables** (then set `AUTH_SECRET` in `.env`, e.g. with `openssl rand -base64 32`):
   ```bash
   cp .env.example .env
   ```
5. **Start PostgreSQL database with Docker**:
   ```bash
   docker compose up -d db
   ```
6. **Approve post-install scripts (Prisma/esbuild)**:
   ```bash
   npm install-scripts approve @prisma/client @prisma/engines prisma esbuild unrs-resolver
   ```
7. **Sync database schema and generate Prisma Client**:
   ```bash
   npx prisma db push
   ```
8. **Run development server**:
   ```bash
   npm run dev
   ```
9. Access the app at **`http://localhost:3000`**.

### 🧪 Code Validation & Quality

Before submitting your Pull Request, run the following checks:

```bash
# Code linting
npm run lint

# Unit tests (Vitest)
npm test

# E2E tests (Playwright)
npm run test:e2e

# Portfolio validation script
npm run validate:carteira

# Production build test
npm run build
```

#### Pull Request Rules:
- Create a descriptive branch: `git checkout -b feature/new-dashboard-chart` or `git checkout -b bugfix/cdi-calculation`.
- Ensure all tests pass cleanly in Vitest and Playwright.
- Keep the PR description clear and reference related issues (e.g., `Closes #12`).

---

<a name="português"></a>
## 🇧🇷 Guia em Português

Primeiramente, obrigado pelo seu interesse em contribuir para o **Ignite**! 🎉  
Seja você um iniciante ou um dev sênior, todas as contribuições (desde relatar bugs até sugerir grandes refatorações) são muito bem-vindas.

Para manter o projeto organizado e seguro, pedimos que leia e siga as diretrizes abaixo.

### 🚀 Como Contribuir

#### 1. Encontrou um bug?
- Verifique nas **Issues** do repositório se o problema já não foi relatado.
- Se for inédito, abra uma nova Issue utilizando o template de **Bug Report**:
  - Passo a passo para reproduzir o comportamento.
  - O comportamento esperado vs. o comportamento observado.
  - Screenshots ou logs do terminal (se aplicável).

#### 2. Quer sugerir uma nova funcionalidade?
- Crie uma Issue com o template de **Feature Request** (tag `enhancement`).
- Explique de forma clara o caso de uso e como essa nova funcionalidade melhora a vida de quem investe utilizando o **Ignite**.

#### 3. Quer enviar código (Pull Request)?

##### Passos para rodar localmente:
1. **Faça o Fork** do repositório para a sua conta no GitHub.
2. **Clone** o seu fork para a sua máquina local:
   ```bash
   git clone https://github.com/SEU-USUARIO/Ignite.git
   cd Ignite
   ```
3. **Instale as dependências**:
   ```bash
   npm install
   ```
4. **Configure as variáveis de ambiente** (depois preencha `AUTH_SECRET` no `.env`, ex.: com `openssl rand -base64 32`):
   ```bash
   cp .env.example .env
   ```
5. **Suba o banco de dados PostgreSQL com Docker**:
   ```bash
   docker compose up -d db
   ```
6. **Aprove os scripts de instalação nativos (Prisma/esbuild)**:
   ```bash
   npm install-scripts approve @prisma/client @prisma/engines prisma esbuild unrs-resolver
   ```
7. **Sincronize o schema do banco e gere os tipos do Prisma**:
   ```bash
   npx prisma db push
   ```
8. **Inicie o servidor de desenvolvimento**:
   ```bash
   npm run dev
   ```
9. A aplicação estará rodando em **`http://localhost:3000`**.

### 🧪 Validação e Qualidade do Código

Antes de abrir seu Pull Request, execute os comandos de verificação:

```bash
# Verificação de linting
npm run lint

# Testes unitários (Vitest)
npm test

# Testes End-to-End (Playwright)
npm run test:e2e

# Sanidade matemática da carteira
npm run validate:carteira

# Validação do build de produção
npm run build
```

#### Regras para o Pull Request (PR):
- Crie uma *branch* descritiva: `git checkout -b feature/nova-interface` ou `git checkout -b bugfix/calculo-cdi`.
- Certifique-se de que todos os testes no Vitest e Playwright passam sem erros.
- Mantenha a descrição do seu PR clara, referenciando a Issue relacionada (ex: `Closes #12`).

---

## 📜 Code of Conduct / Código de Conduta
O ambiente de código aberto deve ser seguro, inclusivo e colaborativo. Ao contribuir com este projeto, você concorda em respeitar todos os colaboradores e manter as discussões focadas no aprimoramento técnico.

*The open-source environment must be safe, inclusive, and collaborative. By contributing, you agree to respect all contributors and keep discussions focused on technical improvement.*

---

<p align="center">
  <sub>⚡ Thank you for helping make <strong>Ignite</strong> the best open-source Portfolio Management platform! / Obrigado por tornar o <strong>Ignite</strong> incrível!</sub>
</p>
