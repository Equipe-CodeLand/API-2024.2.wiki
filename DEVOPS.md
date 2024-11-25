<br id="inicio">

<h1 align="center">DevOps</h1>

<span id="sobre">

# :bookmark_tabs: Integração Contínua:

Integração Contínua (CI) é uma prática de desenvolvimento de software onde múltiplos desenvolvedores integram suas alterações de código em um repositório compartilhado com frequência, geralmente várias vezes ao dia. O objetivo principal da CI é detectar erros rapidamente e melhorar a qualidade do software, permitindo que a equipe entregue software funcional e atualizado em intervalos mais curtos.

## **Objetivo da CI no Projeto**

O processo de Integração Contínua (CI) para o projeto de estação meteorológica tem como objetivo assegurar que todas as atualizações de código na branch “develop” sejam automaticamente verificadas quanto à qualidade, consistência e integridade. Para isso, utilizamos o GitHub Actions para configurar uma pipeline que realiza etapas essenciais, incluindo **instalação de dependências**, **verificação de padrões de código (linting)** e **geração de build do sistema**.

## **Etapas do Processo de CI**

O processo de CI é ativado a cada novo commit e pull request realizado na branch “develop” (nos repositórios Front-End e Back-End), e inclui as seguintes etapas:

- **Instalação de Dependências**:  Automatizamos a instalação das bibliotecas e ferramentas necessárias.
- **Linting**: Realizamos uma verificação de aderência aos padrões de codificação.
- **Build**: Compilamos o projeto para garantir que a geração do build ocorra sem problemas.

## **Pipeline de CI com GitHub Actions**
```yaml
name: CI

on:
  push:
    branches:
      - develop
  pull_request:
    branches:
      - develop

jobs:
  build-and-test:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout code
        uses: actions/checkout@v3
      - name: Setup Node.js
        uses: actions/setup-node@v3
        with:
          node-version: '20'
      - name: Install dependencies
        run: npm install
      - name: Lint code
        run: npm run lint
      - name: Build project
        run: npm run build
```

## **Fluxo de Desenvolvimento**

O fluxo de desenvolvimento é organizado em uma estratégia de branches para garantir um processo eficiente e seguro:

- **Branch “main”**: Representa a versão estável do código, pronta para ser usada em produção.
- **Branch “develop”**: Serve como o ambiente principal de desenvolvimento onde as novas funcionalidades e correções são integradas.
- **Branches de Features**: Criadas a partir da “develop” para implementar novas funcionalidades ou corrigir bugs. Após a conclusão, um pull request é feito para mesclar na “develop”.

### **Passos do Fluxo de Desenvolvimento**
1. Atribuição de uma tarefa presente no Jira.
2. Criação de uma branch de feature a partir da “develop” para realizar a tarefa.
3. Implementação e testes locais da funcionalidade.
4. Commits padronizados de acordo com a documentação de Padrão de Commit e Rastreamento de Requisitos.
4. Criação de um pull request para a branch “develop”.
5. Execução da pipeline de CI no GitHub Actions.
6. Revisão de código por outros membros da equipe.
7. Mesclagem do código com a branch “main” após a aprovação e sucesso no processo de CI.

## **Significado e Resolução de Erros no Processo de CI**

Após cada commit, o desenvolvedor deve aguardar o término das pipelines e caso ocorram erros na pipeline de CI, seguir as instruções abaixo:

- **Erro na Instalação de Dependências**: Indica problemas com pacotes ou versões conflitantes.
  - **Solução**: Revisar o `package.json` e garantir que as versões sejam compatíveis. Verificar logs detalhados e tentar reinstalar as dependências.

- **Erro de Linting**: Aponta problemas de formatação ou violações das regras de codificação.
  - **Solução**: Corrigir o código seguindo os padrões estabelecidos pelo linter (ESLint) e reexecutar a pipeline.

- **Erro na Build**: Indica que o projeto não pôde ser compilado devido a problemas de código ou configuração.
  - **Solução**: Analisar os logs para identificar a causa, verificar dependências e ajustar os arquivos de configuração se necessário.

<br>

# :bookmark_tabs: Rastreabilidade de requisitos:
<p>
A rastreabilidade de requisitos permite monitorar cada requisito ao longo do ciclo de desenvolvimento, ligando-os diretamente às atividades de implementação e validação. No nosso projeto, cada requisito é identificado por um nome e um ID único. Para garantir rastreabilidade, todo commit deve seguir o padrão - R: N, onde R representa "Requisito" e N é o número do requisito. 
</p>

**Exemplo:**

Para o requisito número 4, o commit ficaria:
```bash
git commit -m "✨ feat: Funcao de criacao de usuario - R:4"
```

## Benefícios

- **Visibilidade:** Facilita o monitoramento do status e do progresso dos requisitos.
- **Controle de Mudanças:** Permite identificar rapidamente o impacto de alterações.
- **Qualidade:** A rastreabilidade ajuda a manter o alinhamento com os objetivos do projeto, garantindo que cada requisito seja atendido corretamente.

Esse processo assegura que todos os requisitos estejam claros, rastreáveis e alinhados ao longo do desenvolvimento, promovendo um histórico organizado e fácil de auditar.

> 🔗 Links das Tarefas
> <ul>
> <li>Tarefas: <a href="https://github.com/Equipe-CodeLand/API-2024.2/wiki/Tarefas">acesse aqui!</a></li>
> <li>Lista de requisitos: <a href="https://github.com/Equipe-CodeLand/API-2024.2/wiki/Lista de Requisitos">acesse aqui!</a></li>
> </ul>
  
<br>

## Processo de Criação de Tarefas

As tarefas são criadas a partir de requisitos previamente identificados. Cada tarefa deve conter:

- **Nome**: Descreve claramente o que a tarefa se propõe a realizar.
- **Objetivo**: Define o propósito da tarefa, detalhando o que deve ser alcançado.
- **Critério de Aceitação**: Especifica as condições que a tarefa precisa cumprir para ser considerada completa e validada.

## Identificação das Tarefas

Para manter um vínculo entre as tarefas e seus requisitos, cada tarefa recebe uma referência ao requisito correspondente no seu nome. Esse padrão é seguido utilizando o formato `R:N`, onde `N` representa o número do requisito associado.

## Estimativa de Esforço

A estimativa de esforço para cada tarefa é determinada usando a técnica do **Planning Poker**. A equipe define os pontos de complexidade e tempo necessários para a conclusão de cada tarefa, de acordo com a tabela de pesos abaixo:

<table>
  <thead>
    <tr>
      <th>Peso</th>
      <th>Dias</th>
      <th>Horas</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>1</td>
      <td>30min</td>
      <td>5min</td>
    </tr>
    <tr>
      <td>2</td>
      <td>1h</td>
      <td>15min</td>
    </tr>
    <tr>
      <td>3</td>
      <td>1</td>
      <td>2h</td>
    </tr>
    <tr>
      <td>5</td>
      <td>2</td>
      <td>4h</td>
    </tr>
    <tr>
      <td>8</td>
      <td>5</td>
      <td>10h</td>
    </tr>
    <tr>
      <td>13</td>
      <td>10</td>
      <td>20h</td>
    </tr>
    <tr>
      <td>21</td>
      <td>15</td>
      <td>30h</td>
    </tr>
    <tr>
      <td>34</td>
      <td>20</td>
      <td>40h</td>
    </tr>
    <tr>
      <td>55</td>
      <td>21</td>
      <td>42h</td>
    </tr>
    <tr>
      <td>89</td>
      <td>Quase impossível</td>
      <td>Quase impossível</td>
    </tr>
  </tbody>
</table>

Essa abordagem permite que a equipe mantenha uma visão clara do esforço necessário para cada tarefa e facilita o planejamento e acompanhamento do progresso do projeto.

<br>

# :bookmark_tabs: **Deploy Automático:**

O deploy automático permite o sistema ser constantemente atualizado em um ambiente de produção, sem intervenção manual, através de uma série de etapas que automatizam o deploy desta nova versão. Essa abordagem garante que as atualizações sejam aplicadas com rapidez e consistência, reduzindo o tempo de entrega e o risco de erros manuais.

## **Resumo do Processo**

A cada nova versão estável da branch ‘develop’, o front-end e back-end criam uma nova imagem Docker do repositório/serviço e enviam para o Docker Hub. Após a atualização da imagem, uma instância EC2 da AWS será responsável por baixar a nova imagem e atualizar os containers.

## **Etapas do Processo**

O processo se inicia a cada commit na branch **develop**.
- **Checkout do Código**: Obter a versão mais recente do código.
- **Instalar Dependências**: Instalar pacotes npm.
- **Build da Aplicação**: Compilar o código e rodar testes.
- **Build da Imagem Docker**: Criar uma imagem Docker com o código.
- **Push da Imagem**: Push da imagem para Docker Hub.
- **Deploy Automático**: Deploy automático na EC2.


## **Pipeline de Deploy**

### Front-End

```yaml
name: CI/CD - Front-end

on:
  push:
    branches:
      - develop

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout do Código
        uses: actions/checkout@v2

      - name: Instalar Dependências
        run: npm install

      - name: Build da Aplicação
        run: npm run build

     - name: Login no Docker Hub
        run: echo "${{ secrets.DOCKERHUB_TOKEN }}" | docker login -u velipefieira--password-stdin    
 
      - name: Build e Push da Imagem Docker
        run: |
          docker build -t velipefieira/frontend:latest -f Dockerfile .
          docker push velipefieira/frontend:latest

  deploy:
    runs-on: ubuntu-latest
    needs: build

    steps:
      - name: Deploy na instância EC2
        uses: appleboy/ssh-action@v0.1.6
        with:
          host: ${{ secrets.IP_FRONT }}
          username: ubuntu
          key: ${{ secrets.KEY_FRONT }}
          script: |
            sudo docker pull velipefieira/frontend:latest
            sudo docker stop frontend || true
            sudo docker rm frontend || true
            sudo docker run -d --name frontend -p 80:80 velipefieira/frontend:latest
```
### Back-End

```yaml
name: CI/CD - Back-end

on:
  push:
    branches:
      - develop

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout do Código
        uses: actions/checkout@v2

      - name: Login no Docker Hub
        run: echo "${{ secrets.DOCKERHUB_TOKEN }}" | docker login -u usuarioDockerHub --password-stdin    

      - name: Build e Push da Imagem Docker do serviço do sistema
        run: |
          docker build -t velipefieira/sistema:latest -f Dockerfile .
          docker push velipefieira/sistema:latest

      - name: Build e Push da Imagem Docker do serviço para recepção de dados
        run: |
          docker build -t velipefieira/recepcao:latest -f Dockerfile .
          docker push velipefieira/recepcao:latest

  deploy_sistema:
    runs-on: ubuntu-latest
    needs: build

    steps:
      - name: Deploy do Sistema na instância EC2 (Servidor 1)
        uses: appleboy/ssh-action@v0.1.6
        with:
          host: ${{ secrets.IP_SISTEMA }}
          username: ubuntu
          key: ${{ secrets.KEY_SISTEMA }}
          script: |
            sudo docker pull velipefieira/sistema:latest
            sudo docker stop sistema || true
            sudo docker rm sistema || true
            sudo docker run -d --name sistema -p 5000:5000 velipefieira/sistema:latest

  deploy_recepcao:
    runs-on: ubuntu-latest
    needs: build

    steps:
      - name: Deploy do Serviço de Recepção na instância EC2 (Servidor 2)
        uses: appleboy/ssh-action@v0.1.6
        with:
          host: ${{ secrets.IP_RECEPCAO }}
          username: ubuntu
          key: ${{ secrets.KEY_RECEPCAO }}
          script: |
            sudo docker pull velipefieira/recepcao:latest
            sudo docker stop recepcao || true
            sudo docker rm recepcao || true
            sudo docker run -d --name recepcao -p 5001:5001 velipefieira/recepcao:latest
```

# :bookmark_tabs: Testes Integração

No projeto, o sistema envolve a coleta de dados por uma estação embarcada (utilizando Python), processamento no backend e exibição no frontend em React TypeScript. Para garantir a confiabilidade e integração entre as partes do sistema, implementamos um conjunto de testes unitários e testes de integração, executados automaticamente através de uma pipeline CI/CD configurada no GitHub Actions.

## Momentos de Execução dos Testes

1. **No momento do commit no repositório**.
2. **Ao abrir um Pull Request**.
3. **Durante o merge de um Pull Request**.
4. **Manualmente**, sempre que o desenvolvedor desejar, executando `npm test` localmente.

## Armazenamento e Rastreamento dos Testes

Para cada uma das ações automáticas mencionadas acima (1 a 3), o GitHub Actions realiza os testes e armazena os resultados, sejam eles de sucesso ou de falha, incluindo logs detalhados. Isso permite que o histórico de execução dos testes seja acessado a qualquer momento.

## Ações em Caso de Erro

- **Erro devido a uma alteração específica**: A pessoa que realizou o commit é responsável por corrigir o erro.
- **Erro introduzido por uma alteração anterior**: O desenvolvedor deve analisar o fluxo de execução no GitHub Actions para identificar o commit ou Pull Request responsável e comunicar a equipe ou o responsável pela modificação.

## Responsabilidade pela Correção

- Quem introduziu o erro (ou o responsável pela alteração) é encarregado de realizar a correção.

## Relatório dos Testes

- Após cada commit, Pull Request e merge, o GitHub Actions gera um relatório dos testes executados, disponível na interface de **GitHub Actions** do repositório.
- Os desenvolvedores também podem visualizar o status de execução dos testes diretamente na página do repositório no GitHub.

---

## Pipeline

### Trigger

- Qualquer commit, Pull Request ou merge.

### Etapas

1. **Checkout do Código**: Obtém a versão mais recente do repositório.
2. **Instalação das Dependências**: Executa `npm install` para garantir o ambiente correto.
3. **Execução dos Testes**: Utiliza o **Jest** para rodar testes de integração.

---

## Pipeline CI/Teste do Back-End (GitHub Actions)

```yaml
name: Run Jest Tests

on:
  push:
  pull_request:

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
      continue-on-error: true
