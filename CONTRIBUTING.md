# Contribuindo com o Ignite

Primeiramente, obrigado pelo seu interesse em contribuir para o **Ignite**! 🎉  
Seja você um iniciante ou um dev sênior, todas as contribuições (desde relatar bugs até sugerir grandes refatorações) são muito bem-vindas.

Para manter o projeto organizado e seguro, pedimos que leia e siga as diretrizes abaixo.

---

## 🚀 Como Contribuir

### 1. Encontrou um bug?
Se você identificou um erro em cálculos matemáticos, falha na busca de cotações ou problema na interface:
- Verifique nas **Issues** do repositório se o problema já não foi relatado.
- Se for inédito, abra uma nova Issue descrevendo detalhadamente:
  - Passo a passo para reproduzir o comportamento.
  - O comportamento esperado vs. o comportamento observado.
  - (Opcional) Screenshots ou logs de terminal.

### 2. Quer sugerir uma nova funcionalidade?
- Crie uma Issue com a tag `enhancement` (melhoria).
- Explique de forma clara o caso de uso e como essa nova funcionalidade melhora a vida de quem investe utilizando o **Ignite**.

### 3. Quer enviar código (Pull Request)?
Excelente! Siga este passo a passo para configurar seu ambiente local:

#### Passos para rodar localmente
1. **Faça o Fork** do repositório para a sua conta no GitHub.
2. **Clone** o seu fork para a sua máquina local:
   ```bash
   git clone https://github.com/SEU-USUARIO/ignite-financas.git
   cd ignite-financas
   ```
3. **Instale as dependências**:
   ```bash
   npm install
   ```
4. **Configure as variáveis de ambiente**:
   ```bash
   cp .env.example .env
   ```
5. **Suba o banco de dados PostgreSQL com Docker**:
   ```bash
   docker-compose up -d db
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

---

## 🧪 Validação e Qualidade do Código

Antes de abrir seu Pull Request, execute os comandos de verificação:

- **Linting**:
  ```bash
  npm run lint
  ```
- **Testes Unitários (Vitest)**:
  ```bash
  npm test
  ```
- **Sanidade da Carteira**:
  ```bash
  npm run validate:carteira
  ```
- **Build do Projeto**:
  ```bash
  npm run build
  ```

#### Regras para o Pull Request (PR)
- Crie uma *branch* descritiva para sua alteração: `git checkout -b feature/nova-interface` ou `git checkout -b bugfix/calculo-cdi`.
- Certifique-se de que todos os testes no Vitest passam sem erros.
- Mantenha a descrição do seu PR clara, referenciando a Issue relacionada (ex: `Fixes #12`).

---

## 📜 Código de Conduta
O ambiente de código aberto deve ser seguro, inclusivo e colaborativo. Ao contribuir com este projeto, você concorda em respeitar todos os colaboradores e manter as discussões focadas no aprimoramento técnico e na comunidade.

---

Obrigado por ajudar a tornar o **Ignite** a melhor plataforma open-source de Gestão de Carteiras! ⚡
