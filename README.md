# Web Portal – Authentication E2E Tests

Projeto de automação de testes end-to-end para o módulo de autenticação
de um portal web, simulando um ambiente real de login corporativo.

## 🧩 Contexto
Este projeto valida o fluxo de autenticação de usuários, cobrindo
cenários positivos, negativos e validações de regras de negócio,
com foco em qualidade, confiabilidade e manutenção dos testes.

## 🛠 Tecnologias e Ferramentas
- JavaScript
- Cypress (E2E)
- Page Object Model (POM)
- Git / GitHub
- Node.js

## 📐 Arquitetura de Testes
- Page Object Model para separação de responsabilidades
- Selectors estáveis utilizando `data-testid`
- Variáveis sensíveis isoladas em `Cypress.env`
- Testes focados em comportamento (BDD style)

## ✅ Cenários Automatizados
- Login com credenciais válidas
- Login com credenciais inválidas
- Validação de campos obrigatórios
- Exibição de mensagens de sucesso e erro

## ▶️ Execução dos Testes
```bash
npm install
npx cypress open
