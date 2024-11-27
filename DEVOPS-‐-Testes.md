# :bookmark_tabs: Testes de Integração

No projeto, o sistema envolve a coleta de dados por uma estação embarcada (utilizando Python), processamento no backend e exibição no frontend em React TypeScript. Para garantir a confiabilidade e integração entre as partes do sistema, implementamos um conjunto de testes unitários e de integração, executados automaticamente através de uma pipeline CI/CD configurada no GitHub Actions.

## Quem cria os testes e quando?

- Os testes são criados **antes do desenvolvimento da funcionalidade**, utilizando mocks para garantir que o teste não ficará dando erro. O desenvolvedor responsável pela feature deve retirar o mock após a implementação da funcionalidade e atualizar o teste para usar dados reais.

### Responsável por criar os testes

- Um desenvolvedor dedicado ou alguém mais experiente em testes (como um QA Engineer) é encarregado dessa tarefa, usando como base os critérios de aceitação das features que precisam ser testadas e criando os testes inicialmente com mocks.

### Fluxo dos testes

1. O teste é criado antes do início da sprint pelo desenvolvedor responsável, tendo como base os critérios de aceitação da feature que precisa de teste (a prioridade das features define quais serão testadas).
2. Os testes são realizados utilizando mocks inicialmente.
3. Os testes criados devem ser colocados na branch `develop`, e sua execução ocorre apenas quando há commit ou pull request nesta branch.
4. O fluxo da equipe segue conforme a documentação de CI.
5. Após o término de uma feature, ao realizar o merge da branch criada para o desenvolvimento da feature, o desenvolvedor deve remover o mock do teste e atualizá-lo para que ele utilize requisições reais e teste o conteúdo da feature.

## Motivação para criar testes de integração

- **Garantir confiabilidade**: Valida que diferentes partes do sistema funcionam corretamente juntas.
- **Evitar falhas críticas**: Identifica problemas que não seriam detectados por testes unitários isolados.
- **Facilitar manutenção**: Permite confiança ao realizar alterações ou refatorações.

---

## Momentos de Execução dos Testes

1. A cada commit na branch **develop**.
2. **Manualmente**, sempre que o desenvolvedor desejar, executando `npm test` localmente.

## Armazenamento e Rastreamento dos Testes

Para cada commit realizado na branch `develop`, o GitHub Actions executa os testes e armazena os resultados, incluindo logs detalhados. Isso permite que o histórico de execução dos testes seja acessado a qualquer momento.

## Ações em Caso de Erro

- **Erro devido a uma alteração específica**: Se o erro ocorreu devido a uma alteração específica da pessoa que desenvolveu o código, essa pessoa é a responsável por corrigir.
- **Erro introduzido por uma alteração anterior**: O desenvolvedor deve analisar o fluxo de execução no GitHub Actions para identificar o commit ou pull request responsável e comunicar a equipe e, principalmente, o responsável pela modificação no principal canal de comunicação da equipe.

## Relatório dos Testes

- Após cada commit na branch `develop` e a cada pull request, o GitHub Actions gera um relatório dos testes executados, disponível na interface do **GitHub Actions** do repositório.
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

## Testes de Integração (Alerta) - Back-End

Este arquivo contém testes de integração para as rotas e funcionalidades relacionadas ao **AlertaController** que interage com o Firebase Firestore. Os testes verificam a criação e recuperação de **estações**, **parâmetros** e **alertas**. Este teste foi selecionado devido ao fato de que a base do projeto depende das estações e parâmetros e o alerta precisa da relação entre eles para poder existir, logo um teste de integração no alerta garantiria a verificação se o parametro e a estação estão conseguindo ser integrados.

## Descrição dos Testes:

### 1. **Criação de Estação (beforeAll)**
Antes de todos os testes, uma estação de exemplo é criada e o ID da estação é armazenado para ser usado nos testes subsequentes. A resposta esperada é um status HTTP **201** (Criado).

### 2. **Deletar Estação (afterAll)**
Após a execução dos testes, a estação criada é removida da base de dados.

### 3. **Buscar Estação por ID**
- **Objetivo**: Verificar se a estação criada pode ser recuperada corretamente pelo ID.
- **Expectativa**: O status HTTP deve ser **200** (OK) e o corpo da resposta deve conter o ID correto da estação.

### 4. **Cadastro de Parâmetro**
- **Objetivo**: Verificar se é possível cadastrar um novo parâmetro.
- **Expectativa**: O parâmetro deve ser cadastrado com sucesso e um ID deve ser retornado.

### 5. **Cadastro de Alerta**
- **Objetivo**: Testar o cadastro de um alerta que envolve uma estação e um parâmetro.
- **Expectativa**: O alerta deve ser salvo corretamente no Firestore e seu ID deve ser retornado.

### 6. **Buscar Todos os Alertas**
- **Objetivo**: Verificar se todos os alertas cadastrados podem ser recuperados.
- **Expectativa**: A resposta deve ser um array e o alerta previamente criado deve estar presente na lista.

## Resumo:
Esses testes garantem que a aplicação seja capaz de cadastrar, recuperar e listar alertas, estações e parâmetros corretamente, com a interação adequada com o Firebase Firestore.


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

## Teste: Renderização da Página "Alertas" - Front-End

## Objetivo
Este teste tem como objetivo verificar se a página **Alertas** consegue ter seu html carregado corretamente sem erros, garantindo que os elementos principais da página, como o título e o sidebar, sejam exibidos conforme o esperado.

## O que o teste faz
1. **Renderiza o Componente Alertas:**
   - O componente `Alertas` é renderizado dentro de um `MemoryRouter` do React Router. O `MemoryRouter` é usado para emular o roteamento de navegação sem precisar de um servidor, permitindo que a navegação seja simulada de maneira isolada no teste.
   
2. **Verifica a Renderização do Título:**
   - O teste espera que o título "Alertas cadastrados" seja exibido na tela. Isso é feito utilizando o método `getByText`, que busca um texto na tela e verifica se ele está presente. A verificação é feita de forma assíncrona usando `waitFor` para aguardar a renderização completa antes de validar o título.

3. **Verifica a Existência do Sidebar:**
   - O teste também verifica se o `sidebar` da página é renderizado corretamente. Para isso, ele usa `getByTestId` para buscar um elemento que tenha o atributo `data-testid="sidebar"`.

## Resposta Esperada
- **Renderização sem erros:** O componente **Alertas** deve ser renderizado corretamente, sem quebras ou erros de execução.
- **Título presente na tela:** O texto "Alertas cadastrados" deve ser encontrado na tela, indicando que a página está carregada corretamente.
- **Sidebar presente:** O sidebar deve ser renderizado corretamente e encontrado usando o `data-testid` configurado no componente.

## Comportamento Esperado
- O teste deve passar, indicando que a página **Alertas** é renderizada sem falhas e os elementos essenciais (título e sidebar) estão presentes.
- Caso algum desses elementos não seja renderizado ou algum erro ocorra, o teste falhará, e uma mensagem de erro será fornecida.

## Resumo
Este teste verifica a renderização básica da página **Alertas**, assegurando que a interface esteja carregada corretamente com o título e sidebar visíveis. O teste usa `@testing-library/react` para renderização e interações com a UI, garantindo que a página se comporte conforme esperado.


