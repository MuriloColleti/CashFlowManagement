# 🚀 Sistema de Fluxo de Caixa (Cash Flow Management)

Projeto backend desenvolvido com foco em **evolução de nível Júnior → Pleno inicial**, simulando um sistema real de **controle financeiro e fluxo de caixa**, comum em empresas de médio e grande porte.

---

## 🎯 Objetivo do Projeto

Construir uma **API REST profissional** para controle de fluxo de caixa, aplicando:

* Arquitetura em camadas
* Regras de negócio financeiras
* Consistência de dados e transações
* Autenticação e autorização
* Testes unitários e E2E
* Boas práticas de código

> Este projeto foi pensado para demonstrar maturidade técnica compatível com **Desenvolvedor Pleno (inicial)**.

---

## 🧠 Stack Utilizada

* **Backend:** NestJS
* **Frontend:** Next.js
* **Banco de Dados:** MySQL
* **ORM:** Prisma
* **Autenticação:** JWT
* **Testes Unitários:** Jest
* **Testes E2E (Backend):** Supertest
* **Testes E2E (Frontend):** Playwright
* **Documentação:** Swagger (NestJS)

---

## 🏗️ Arquitetura do Projeto

```
src/
 ├─ modules/          # Módulos do domínio (NestJS)
 │   ├─ auth/
 │   ├─ users/
 │   ├─ categories/
 │   ├─ transactions/
 │   └─ cashflow/
 ├─ common/
 │   ├─ guards/
 │   ├─ filters/
 │   ├─ interceptors/
 │   └─ errors/
 ├─ prisma/
 └─ main.ts
```

---

## 🧩 Modelagem de Dados (Resumo)

### User

* id
* name
* email
* password
* role (admin | user)
* createdAt

### Category

* id
* name
* type (income | expense)

### Transaction

* id
* description
* amount
* type (income | expense)
* date
* categoryId
* userId

### CashFlow

* id
* userId
* balance
* updatedAt

---

## ⚙️ Como Rodar o Projeto

### 1️⃣ Clonar o repositório

```
git clone <repo-url>
cd cashflow-api
```

### 2️⃣ Instalar dependências

```
npm install
```

### 3️⃣ Configurar variáveis de ambiente

Criar arquivo `.env`

```
DATABASE_URL=mysql://user:password@localhost:3306/cashflow
JWT_SECRET=supersecret
```

### 4️⃣ Rodar migrations

```
npx prisma migrate dev
```

### 5️⃣ Iniciar servidor

```
npm run dev
```

---

## 🧪 Testes

### Rodar testes unitários

```
npm run test
```

### Rodar testes E2E

```
npm run test:e2e
```

---

# 🧭 ROADMAP DE DESENVOLVIMENTO (MICROTAREFAS)

## 🔹 ETAPA 1 – Setup Inicial

* [ ] Criar repositório
* [ ] Configurar Node + Express
* [ ] Configurar ESLint e Prettier
* [ ] Criar estrutura de pastas
* [ ] Configurar Prisma
* [ ] Criar banco MySQL

---

## 🔹 ETAPA 2 – Autenticação (NestJS)

### Microtarefas

* [ ] Criar módulo Auth
* [ ] Criar User entity (Prisma)
* [ ] Criar AuthService
* [ ] Implementar cadastro de usuário
* [ ] Hash de senha (bcrypt)
* [ ] Implementar login
* [ ] Gerar JWT
* [ ] Criar JwtAuthGuard
* [ ] Criar RolesGuard

---

## 🔹 ETAPA 3 – Categorias Financeiras

### Microtarefas

* [ ] Criar model Category
* [ ] Criar migration
* [ ] Criar CategoryRepository
* [ ] Criar service de criação de categoria
* [ ] Validar tipo (income | expense)
* [ ] Criar controller
* [ ] Criar testes unitários

---

## 🔹 ETAPA 4 – Lançamentos Financeiros (CORE)

### Microtarefas

* [ ] Criar módulo Transactions
* [ ] Criar Transaction entity (Prisma)
* [ ] Criar TransactionService
* [ ] Criar regra: saldo não pode ficar negativo
* [ ] Implementar transação com Prisma `$transaction`
* [ ] Atualizar saldo em CashFlow
* [ ] Criar estorno de lançamento
* [ ] Criar TransactionController

---

## 🔹 ETAPA 5 – Relatórios e Consultas

### Microtarefas

* [ ] Fluxo de caixa por período
* [ ] Total de entradas vs saídas
* [ ] Saldo atual
* [ ] Agrupamento por categoria

---

## 🔹 ETAPA 6 – Tratamento de Erros

### Microtarefas

* [ ] Criar classe AppError
* [ ] Criar middleware global de erro
* [ ] Mapear erros HTTP
* [ ] Remover try/catch desnecessários dos controllers

---

## 🔹 ETAPA 7 – Testes (Playwright + Jest)

### Microtarefas

* [ ] Configurar Jest no backend (NestJS)
* [ ] Criar testes unitários do TransactionService
* [ ] Criar testes de regra de saldo
* [ ] Configurar Playwright no frontend
* [ ] Criar teste E2E de login
* [ ] Criar teste E2E de criação de lançamento
* [ ] Criar teste E2E de estorno
* [ ] Rodar testes no CI

---

## 🔹 ETAPA 8 – Documentação

### Microtarefas

* [ ] Configurar Swagger no NestJS
* [ ] Documentar endpoints
* [ ] Criar README frontend (Next.js)
* [ ] Explicar decisões técnicas

---

## 🧠 O Que Esse Projeto Demonstra

* Regras de negócio financeiras
* Consistência de dados com transações
* Arquitetura madura
* Testes aplicados a domínio crítico

📌 **Conclusão:** projeto alinhado ao nível **Pleno inicial**.

---

## 📎 Próximos Passos

* Dockerizar o projeto
* Criar CI/CD
* Criar dashboard frontend

---

Se você consegue explicar esse projeto em uma entrevista, **você não é mais júnior**.
