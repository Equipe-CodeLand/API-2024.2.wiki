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


# :bookmark_tabs: Testes de Qualidade

## Objetivo

Garantir a qualidade do código através de análises automatizadas realizadas pelo SonarCloud, utilizando métricas como cobertura de testes, duplicação de código, bugs, vulnerabilidades e code smells. O objetivo é assegurar que o código atenda a padrões de qualidade previamente estabelecidos e que seja confiável para produção.
Utilizando o conceito da integração e entrega contínua, o teste de qualidade com o SonarCloud pode ser incorporado em pipelines, que vão ser executadas automaticamente após algum "gatilho" específico, que pode ser um commit ou pull request em alguma branch específica (como a develop) por exemplo, e com isso, através do relatório gerado no SonarCloud, é possível receber uma análise da qualidade do código, que pode ajudar a encontrar problemas no seu estágio inicial, fazendo com que a equipe possa arrumar o erro, e talvez evitar algo que, após um tempo, poderia virar um problema muito maior.

## Funcionamento

O SonarCloud é integrado ao GitHub Actions, que desempenha um papel crucial na automação do processo de análise de qualidade do código. O GitHub Actions é uma plataforma de CI/CD (Integração Contínua e Entrega Contínua) que permite automatizar workflows diretamente no repositório do GitHub.

No caso do SonarCloud, o GitHub Actions é responsável por disparar a análise de qualidade do código de forma automática sempre que há um novo commit ou pull request nas branches configuradas. Isso garante que a qualidade do código seja constantemente verificada, sem a necessidade de intervenções manuais, tornando o processo eficiente e ágil.

O workflow do GitHub Actions é executado de forma consistente e confiável, realizando as seguintes etapas automaticamente:
   1. Checkout do código: Obtém a versão mais recente do código do repositório.
   2. Configuração do ambiente: Instala as dependências necessárias, como o Node.js e o Java 17, que são fundamentais para a execução do SonarScanner, a ferramenta que realiza a análise estática do código.
   3. Execução da análise de qualidade: O SonarScanner analisa o código e envia os resultados para o SonarCloud, onde as métricas de qualidade são processadas.
   4. Verificação do Quality Gate: Após a análise, o GitHub Actions verifica se o código passou no Quality Gate do SonarCloud, que é um conjunto de critérios de qualidade que o código precisa atender para ser considerado pronto para produção.

Essa automação do GitHub Actions permite que a análise de qualidade do código seja realizada de forma contínua, garantindo que cada alteração no código seja sempre verificada contra os critérios de qualidade. Além disso, reduz o risco de erros manuais e aumenta a confiabilidade do processo, uma vez que o pipeline é executado de forma consistente, sempre que um novo código é enviado.

### Quem configura o SonarCloud e quando?

A configuração inicial do SonarCloud é feita pelo desenvolvedor ou DevOps da equipe. A análise é executada automaticamente em momentos-chave do desenvolvimento:

- A cada commit ou pull request em branches monitoradas.
- Após o merge em branches principais, como develop ou main.

### Responsável pela análise

Todos os desenvolvedores são responsáveis por garantir que seu código atenda aos critérios de qualidade definidos pelo Quality Gate do SonarCloud. Caso a análise falhe, o desenvolvedor que realizou a última alteração é responsável por corrigir os problemas apontados.

## Fluxo de análise

1. Commit/Pull Request:
   - A análise é disparada automaticamente ao realizar um commit ou abrir um pull request nas branches configuradas.
2. Execução no GitHub Actions:
   - O pipeline realiza as seguintes etapas:
     - Faz o checkout do repositório.
     - Instala as dependências.
     - Executa a análise do código com o SonarScanner.
     - Envia os resultados para o SonarCloud.
3. SonarCloud
   - Processa os dados enviados e aplica as regras do Quality Gate.
   - Retorna o status da análise ao GitHub Actions.
4. Resultados
   - Passou no Quality Gate: O pipeline continua sem erros.
   - Falhou no Quality Gate: O pipeline é interrompido, indicando que há problemas no código que precisam ser resolvidos.

## Motivação para o uso do SonarCloud
   - Garantir qualidade: Identifica problemas no código antes de entrar em produção.
   - Evitar débito técnico: Ajuda a manter o código limpo e sustentável.
   - Segurança: Detecta vulnerabilidades que podem ser exploradas.
   - Colaboração: Promove boas práticas de desenvolvimento em equipe.

## Critérios do Quality Gate
   - O Quality Gate é um conjunto de critérios ou requisitos definidos para avaliar a qualidade do código em uma análise automatizada, como a feita pelo SonarCloud. O código precisa passar pela análise dele para garantir que atende a padrões mínimos antes de ser considerado pronto para produção.

   - Esses critérios têm como objetivo identificar potenciais problemas no código, como falhas de segurança, código redundante, baixa cobertura de testes, e complexidade excessiva. Se o código não atender a um ou mais desses critérios, ele "falha" no Quality Gate, o que impede que o código seja integrado ou liberado para produção.

   - O Quality Gate é configurado com uma combinação de métricas que avaliam diferentes aspectos do código, como:

     - Cobertura de Testes: Verifica a porcentagem de código que é coberto por testes automatizados. Um valor baixo pode indicar que o código não está suficientemente testado, o que aumenta o risco de bugs e falhas no futuro.

     - Code Smells: Refere-se a trechos de código que podem não ser errados, mas são considerados subótimos ou difíceis de manter. Isso pode incluir código repetido, nomes de variáveis pouco claros, ou estruturações que podem ser melhoradas.

     - Vulnerabilidades: Analisa o código em busca de falhas de segurança que podem ser exploradas por atacantes, como injeções de SQL, falhas de autenticação, ou vazamento de dados sensíveis.

     - Complexidade: Mede o quão difícil é entender ou modificar o código. Códigos muito complexos podem ser mais difíceis de manter, testar e depurar.

   - Portanto, o Quality Gate ajuda a manter a qualidade do código, garantindo que ele esteja alinhado com as melhores práticas de desenvolvimento e seguro para ser usado em produção.

## Ações em caso no código não passar pelo Quality Gate
  1. Identificar o problema:
     - Acesse o relatório detalhado no SonarCloud para revisar as métricas e identificar os pontos que falharam.
  2. Responsável pela correção:
     - O desenvolvedor que realizou o último commit ou pull request deve corrigir os problemas.
  3. Reanálise:
     - Após corrigir o código, um novo commit ou push será analisado automaticamente pelo SonarCloud para ver se os problemas foram solucionados e se o código passou pelo Quality Gate.

## Pipeline de Análise no Github Actions

### Front-End:

```yaml
name: SonarCloud Scan // Nome do arquivo

on:
  push:
    branches:
      - testes-sonar
  pull_request:
    types: [opened, synchronize, reopened]
    branches:
      - testes-sonar

jobs:
  sonarcloud:
    runs-on: ubuntu-latest
    steps:
      - name: Check out the code
        uses: actions/checkout@v2

      - name: Set up Node.js
        uses: actions/setup-node@v3
        with:
          node-version: '20'

      - name: Install Java 17
        uses: actions/setup-java@v3
        with:
          java-version: '17'
          distribution: 'temurin'

      - name: Install dependencies
        run: npm install

      - name: Run SonarCloud Scan
        env:
          SONAR_TOKEN: ${{ secrets.SONAR_TOKEN }}
        run: |
          npx sonar-scanner -Dsonar.projectKey=Equipe-CodeLand_API-2024.2-Front-End -Dsonar.organization=equipe-codeland -Dsonar.host.url=https://sonarcloud.io
          
      - name: Check Quality Gate
        env:
          SONAR_TOKEN: ${{ secrets.SONAR_TOKEN }}
        run: |
          STATUS=$(curl -s -u $SONAR_TOKEN: "https://sonarcloud.io/api/qualitygates/project_status?projectKey=Equipe-CodeLand_API-2024.2-Front-End" | jq -r '.projectStatus.status')
          echo "Quality Gate Status: $STATUS"
          if [ "$STATUS" != "OK" ]; then
            echo "Quality Gate failed!"
            exit 1
          fi

```
O código acima define o workflow chamado "SonarCloud Scan", que é acionado sempre que ocorre um push ou pull request na branch especificada. Após ser acionado, o workflow realiza as seguintes etapas: primeiro, ele acessa o código-fonte, configura o ambiente Node.js e prepara o ambiente Java 17, necessário para a execução do SonarScanner. Em seguida, instala as dependências necessárias do projeto. Após essa configuração inicial, o comando npx sonar-scanner executa a análise do código, identificando o projeto através do projectKey no SonarCloud. Finalmente, o workflow verifica o Quality Gate, que avalia a qualidade do código com base nos critérios estabelecidos. Se o código passar no Quality Gate, o status será "OK". Caso contrário, o workflow indicará que ocorreu uma falha.

## Resultados do SonarCloud
  1. Relatórios detalhados:
    - Os relatórios ficam disponíveis na interface do SonarCloud, exibindo métricas como bugs, vulnerabilidades, duplicação de código e cobertura de testes.
  2. Histórico de análises:
    - Todos os commits analisados ficam registrados, permitindo acompanhar a evolução da qualidade do código ao longo do tempo.

## Considerações finais

Os testes com o SonarCloud garantem que o código seja analisado continuamente e que qualquer problema seja identificado e corrigido antes de ser enviado para produção. Esse processo melhora a qualidade do software, reduz riscos e facilita a manutenção do sistema no longo prazo.
