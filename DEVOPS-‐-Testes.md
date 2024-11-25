# :bookmark_tabs: Testes de Integração

No projeto, o sistema envolve a coleta de dados por uma estação embarcada (utilizando Python), processamento no backend e exibição no frontend em React TypeScript. Para garantir a confiabilidade e integração entre as partes do sistema, implementamos um conjunto de testes unitários e de integração, executados automaticamente através de uma pipeline CI/CD configurada no GitHub Actions.

## 1. Quem cria os testes e quando?

### Abordagem TDD (Test-Driven Development)
- Os testes são criados **antes do desenvolvimento da funcionalidade**.
- Inicialmente, os testes falharão (pois a funcionalidade ainda não foi implementada), mas isso é esperado. O objetivo é corrigir os erros ao desenvolver a funcionalidade até que os testes passem. Esse processo guia o desenvolvimento de forma estruturada.

### Responsável por criar os testes
- Um desenvolvedor dedicado ou alguém mais experiente em testes (como um QA Engineer) é encarregado dessa tarefa.

## 2. É necessário concluir a tarefa antes de criar o teste?
- **Não.** No TDD, os testes são criados antes da implementação.
- Isso permite validar que a funcionalidade foi implementada corretamente assim que os testes passam.

## 3. Motivação para criar testes de integração
- **Garantir confiabilidade**: Valida que diferentes partes do sistema funcionam corretamente juntas.
- **Evitar falhas críticas**: Identifica problemas que não seriam detectados por testes unitários isolados.
- **Facilitar manutenção**: Permite confiança ao realizar alterações ou refatorações.

---

## Momentos de Execução dos Testes

1. A cada commit na branch **develop**.
2. **Manualmente**, sempre que o desenvolvedor desejar, executando `npm test` localmente.

## Armazenamento e Rastreamento dos Testes

Para cada commit realizado na branch develop, o GitHub Actions realiza os testes e armazena os resultados, sejam eles de sucesso ou de falha, incluindo logs detalhados. Isso permite que o histórico de execução dos testes seja acessado a qualquer momento.

## Ações em Caso de Erro

- **Erro devido a uma alteração específica**: A pessoa que realizou o commit é responsável por corrigir o erro.
- **Erro introduzido por uma alteração anterior**: O desenvolvedor deve analisar o fluxo de execução no GitHub Actions para identificar o commit ou Pull Request responsável e comunicar a equipe ou o responsável pela modificação no principal canal de comunicação da equipe.

## Responsabilidade pela Correção

- Quem introduziu o erro (ou o responsável pela alteração) é encarregado de realizar a correção.

## Relatório dos Testes

- Após cada commit na develop, Pull Request e merge, o GitHub Actions gera um relatório dos testes executados, disponível na interface do **GitHub Actions** do repositório.
- Os desenvolvedores também podem visualizar o status de execução dos testes diretamente na página do repositório no GitHub.

---

## Etapas do Processo

1. **Checkout do Código**: Obtém a versão mais recente do repositório.
2. **Instalação das Dependências**: Executa `npm install` para garantir o ambiente correto.
3. **Execução dos Testes**: Utiliza o **Jest** para rodar testes de integração.

---

## **Pipeline de Teste de Integração**

### Back-End

```yaml
name: Run Jest Tests

on:
  push:
    branches:
      - develop
  pull_request:
    branches:
      - develop

jobs:
  test:
    runs-on: ubuntu-latest

    steps:
      # Verifica o repositório
      - name: Checkout code
        uses: actions/checkout@v3

      # Copia o arquivo .env do diretório específico para a raiz (se necessário)
      - name: Copiar .env
        run: cp services/sistema-service/.env .env

      # Configura o Node.js
      - name: Set up Node.js
        uses: actions/setup-node@v3

      # Instala as dependências
      - name: Install dependencies
        run: npm install

      # Define as variáveis de ambiente diretamente a partir dos secrets do GitHub
      - name: Set Firebase environment variables
        run: |
          echo "FIREBASE_PROJECT_ID=${{ secrets.FIREBASE_PROJECT_ID }}" >> $GITHUB_ENV
          echo "FIREBASE_CLIENT_EMAIL=${{ secrets.FIREBASE_CLIENT_EMAIL }}" >> $GITHUB_ENV
          echo "FIREBASE_PRIVATE_KEY=${{ secrets.FIREBASE_PRIVATE_KEY }}" >> $GITHUB_ENV

      # Executa os testes com Jest
      - name: Run Jest tests
        run: npm test
```

### Front-End
```yaml
name: Run Tests

on: 
  push:
    branches:
      - develop
  pull_request:
    branches:
      - develop

jobs:
  test:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout code
        uses: actions/checkout@v3

      - name: Set up Node.js
        uses: actions/setup-node@v3
        with:
          node-version: '20.x' # Defina a versão do Node.js que você usa

      - name: Install dependencies
        run: npm install

      - name: Set environment variable for backend URL
        run: echo "REACT_APP_BACKEND_URL=https://localhost:5000" >> .env

      - name: Run tests
        run: npm test
```