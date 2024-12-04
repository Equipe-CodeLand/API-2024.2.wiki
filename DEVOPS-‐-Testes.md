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

# :bookmark_tabs: Testes de Qualidade

## Objetivo

Garantir a qualidade do código através de análises automatizadas realizadas pelo SonarCloud, utilizando métricas como cobertura de testes, duplicação de código, bugs, vulnerabilidades e code smells. O objetivo é assegurar que o código atenda a padrões de qualidade previamente estabelecidos e que seja confiável para produção. Utilizando o conceito da integração e entrega contínua, o teste de qualidade com o SonarCloud pode ser incorporado em pipelines, que vão ser executadas automaticamente após algum "gatilho" específico, que pode ser um commit ou pull request em alguma branch específica (como a develop) por exemplo, e com isso, através do relatório gerado no SonarCloud, é possível receber uma análise da qualidade do código, que pode ajudar a encontrar problemas no seu estágio inicial, fazendo com que a equipe possa arrumar o erro, e talvez evitar algo que, após um tempo, poderia virar um problema muito maior.

## Funcionamento

O SonarCloud é integrado ao GitHub Actions, que desempenha um papel crucial na automação do processo de análise de qualidade do código. O GitHub Actions é uma plataforma de CI/CD (Integração Contínua e Entrega Contínua) que permite automatizar workflows diretamente no repositório do GitHub.

No caso do SonarCloud, o GitHub Actions é responsável por disparar a análise de qualidade do código de forma automática sempre que há um novo commit ou pull request nas branches configuradas. Isso garante que a qualidade do código seja constantemente verificada, sem a necessidade de intervenções manuais, tornando o processo eficiente e ágil.

O workflow do GitHub Actions é executado de forma consistente e confiável, realizando as seguintes etapas automaticamente:

1. Checkout do código: Obtém a versão mais recente do código do repositório.
2. Configuração do ambiente: Instala as dependências necessárias, como o Node.js e o Java 17, que são fundamentais para a execução do SonarScanner, a ferramenta que realiza a análise estática do código.
3. Execução da análise de qualidade: O SonarScanner analisa o código e envia os resultados para o SonarCloud, onde as métricas de qualidade são processadas.
4. Verificação do Quality Gate: Após a análise, o GitHub Actions verifica se o código passou no Quality Gate do SonarCloud, que é um conjunto de critérios de qualidade que o código precisa atender para ser considerado pronto para produção.

Essa automação do GitHub Actions permite que a análise de qualidade do código seja realizada de forma contínua, garantindo que cada alteração no código seja sempre verificada contra os critérios de qualidade. Além disso, reduz o risco de erros manuais e aumenta a confiabilidade do processo, uma vez que o pipeline é executado de forma consistente, sempre que um novo código é enviado.

## Quem configura o SonarCloud e quando?
A configuração inicial do SonarCloud é feita pelo desenvolvedor ou DevOps da equipe. A análise é executada automaticamente em momentos-chave do desenvolvimento, como por exemplo, cada commit ou pull request em branches monitoradas.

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

## Métricas de Qualidade 

### Métrica para ver o tempo médio de resolução de tarefas
- A métrica mede a eficiência da equipe em resolver as tarefas atribuídas dentro de um ciclo de desenvolvimento. Ela avalia quanto tempo, em média, é necessário para que uma tarefa seja iniciada e concluída. 
- A fórmula para calcular essa métrica é: ∑(Tempo de conclusão - Tempo de início) / Número de tarefas concluídas
- Essas informações sobre dia em que a tarefa foi iniciada e finalizada é possível encontrar no Jira da equipe.
- Um exemplo de uso dessa métrica é: se na semana, houveram 7 tarefas, com os seguintes tempos de resolução em dias: 1, 1, 4, 3, 2, 5, 1, o tempo médio seria: (1 + 1 + 4 + 3 + 2 + 5 + 1)/7, que daria aproximadamente 2.42 dias.
- Essa métrica ajuda a ver a eficiência da equipe, e pode ser usada para ver o progresso da equipe conforme as sprint passaram. Com essa métrica, é possível ver se a equipe está com um tempo médio de resolução de tarefas no limite aceitável estabelecido pela equipe, se o limite for ultrapassado, é preciso reavaliar a distribuição de tasks entre os membros da equipe, ver se as tasks estão sendo distribuídas de forma equilibrada, se não está sobrecarregando nenhum desenvolvedor, também é necessário realizar reuniões com a equipe para acompanhar o andamento das tasks. Além disso, a equipe também pode comparar a métrica atual da sprint em comparação com as anteriores, para ver se a equipe evoluiu ou não. Se a equipe evoluiu, isso indica que os processos estão mais eficientes e que as práticas adotadas, como melhorias na distribuição de tarefas ou resolução de bloqueios, estão funcionando, podendo servir como base para continuar aplicando para uma melhora contínua a longo prazo. Se não houve evolução, é necessário identificar os motivos, como falta de clareza nas tarefas ou sobrecarga de trabalho, e tomar medidas corretivas, como redefinir prioridades, revisar o planejamento ou reforçar o acompanhamento das atividades.

### Métrica para ver a taxa de conclusão de tarefas no prazo
- A métrica mede a porcentagem de tarefas que foram concluídas dentro do prazo estipulado. Essa métrica ajuda a avaliar a capacidade da equipe de cumprir prazos e gerenciar suas entregas de forma eficiente.
- Para calcular essa métrica, é preciso pegar o dia que foi iniciada a tarefa, e ver a estimativa de que dia ela deveria ser concluída conforme os dias combinados com a equipe no planejamento da sprint, e ver se essa data está conforme a data em que ela realmente entregou a tarefa. Esses dados podem ser encontrados no Jira, e ali, podemos ver essas informações e tirar dali quantas tarefas foram concluídas e quantas tarefas foram concluídas no prazo.
- A fórmula para calcular essa métrica é: (Número de tarefas concluídas no prazo / Número de tarefas concluídas no total) x 100
- Um exemplo de uso dessa métrica é: se a equipe tinha 14 tarefas concluídas na sprint, e delas, 9 foram entregues no prazo, aplicando a fórmula: (9/14) x 100, vemos que aproximadamente 64% das tarefas foram concluídas no prazo. 
- Essa métrica é importante para ver como está o gerenciamento de tarefas da equipe, e ver se a equipe está cumprindo com os prazos combinados ou não, também é possível ver se as estimativas feitas pela equipe no planejamento da equipe estão condizentes com as reais condições da tarefa. E com essas informações, podemos comparar as sprints para ver se houve uma evolução ou não. Se a equipe demonstrar evolução, isso pode indicar que as estimativas estão mais precisas e que os prazos estão sendo respeitados, sugerindo que o processo de planejamento está funcionando bem. Nesse caso, a equipe pode continuar utilizando as mesmas práticas ou adaptá-las para outros contextos. Se não houver evolução, é necessário identificar os problemas, como falhas no planejamento, subestimação do tempo necessário ou falta de recursos. Medidas corretivas podem incluir:
  - Ajustar as estimativas de prazo durante o planejamento.
  - Realizar retrospectivas para entender os motivos das entregas atrasadas.
  - Reforçar o acompanhamento das tarefas ao longo da sprint, garantindo que eventuais atrasos sejam tratados com antecedência.
  - Redistribuir as tarefas para evitar sobrecarga de alguns membros da equipe.

### Métrica para ver a taxa de erros por entrega
- A métrica mede o número médio de erros detectados em relação ao total de entregas realizadas, no caso, o total de sprints. Isso ajuda a identificar a qualidade do trabalho entregue e a eficiência dos processos de desenvolvimento e testes.
- A fórmula que mede essa métrica é: Total de erros detectados / Total de Sprints finalizadas
- Essa métrica ajuda para avaliar a qualidade das entregas, e tirar uma média para ver se é necessário reforçar os testes para a entrega.
- Nesse caso, através do SonarCloud, é possível ver quantos problemas foram achados no projeto. Após a entrega da Sprint, podemos pegar o total de erros encontrados na análise do Sonar, e utiliza-lo para fazer esse cálculo conforme o número da Sprint. Após o cálculo da métrica, o grupo precisa analisar o resultado, e ver quais ações devem ser tomadas, se é preciso melhorar a cobertura de testes ou não, se é preciso criar um processo de revisão do código antes de colocá-lo na branch develop, ou algo assim. 
- Um exemplo do uso dessa métrica é: Se estamos na Sprint 3, e o SonarCloud, após rodar, detectou 10 erros no código, é preciso fazer o cálculo de 10/3, que quer dizer que tem aproximadamente uma taxa de 3 erros por entrega. É preciso também, ver a seriedade dos erros, algo que o SonarCloud também mede, mostrando se é uma issue com impacto pequeno, médio ou grande na manutenção do código. Após essa análise, cabe ao grupo conversar após a final da sprint, e ver que ação será tomada
- Após calcular a métrica de taxa de erros por entrega, a equipe pode comparar o valor obtido com um limite previamente estabelecido. Esse limite pode variar dependendo da maturidade do projeto, da complexidade do código ou das metas definidas pela equipe no planejamento inicial.
- Se a taxa de erros estiver dentro do limite estabelecido, isso indica que os processos atuais de desenvolvimento e testes estão funcionando adequadamente. Nesse caso, a equipe pode manter as práticas atuais e continuar monitorando regularmente a métrica para garantir a consistência.
- Se a taxa de erros ultrapassar o limite definido pela equipe, é um sinal de alerta de que algo no processo precisa ser ajustado. As ações que podem ser tomadas incluem:
  - Reforçar os testes: Melhorar a cobertura de testes do sistema em geral.
  - Ajustar o processo de revisão: Estabelecer revisões mais rigorosas do código antes de realizar merges na branch principal.
  - Redistribuir tarefas: Avaliar a carga de trabalho da equipe para garantir que tarefas críticas sejam adequadamente priorizadas e revisadas.
  - Reavaliar prazos: Ajustar os cronogramas para evitar pressões excessivas que podem levar a erros no código.
- Além disso, também é possível pegar o valor retornado pela métrica na sprint, e comparar com sprints passadas, para ver o andamento da equipe, se os valores estão evoluindo ou não, e com base nisso, também tomar ações como as citadas anteriormente.

### Métrica para ver o tempo médio da equipe para resolução de problemas

- A métrica mede a eficiência da equipe de desenvolvimento ao corrigir problemas identificados no código. Ele é calculado como o tempo estimado médio necessário para resolver cada problema, considerando os problemas resolvidos em um período específico (como uma sprint de 3 semanas).
- A fórmula que mede essa métrica é: Soma dos tempos estimados para resolução da issue / Número total de issues resolvidas.
- O tempo estimado para resolução da issue é retirado da própria plataforma do Sonar, que mostra na issue a estimativa de esforço para resolver o problema, como é possível ver abaixo:  

<img src="https://github.com/user-attachments/assets/eeec5fe8-1985-4c60-ba48-57ce4c6bc496" alt="Exemplo de issue no SonarCloud" width="500px">

- O número de issues resolvidas é retirado após o final da sprint, quando a equipe conversa e vê os relatórios sobre a qualidade dos testes após a finalização da sprint.
- O objetivo dessa métrica consiste em monitar a eficiência da equipe, pois vê o quão rapidamente a equipe consegue arrumar as issues do código.
- Um exemplo de uso dessa métrica seria, em uma sprint, foi identificado pelo SonarCloud um total de 10 horas totais estimadas para arrumar as issues, e no final da sprint, 20 issues foram arrumadas, logo, aplicando a fórmula, é possível ver que a equipe, levou em média 30 minutos por issue. E por exemplo, se na sprint passada, a equipe tivesse feito a mesma análise, e visto que tinha demorado na média de 50 minutos por issue, é possível ver que houve uma melhora em relação a essa métrica. 
- A complexidade das issues também é algo importante, a equipe deve estabelecer um limite aceitável para ser o tempo médio de resolução as issues em relação a sua complexidade, que é algo possível de encontrar na própria análise do SonarCloud.
- Se após utilizar a fórmula da métrica, fosse encontrado que a equipe está passando do limite aceitável de tempo estabelecido, um plano de ação seria tomado. Seria necessário primeiramente, ver se as estimativas de esforço estão de acordo com a realidade, e após isso, é preciso começar a organizar e priorizar quais issues serão resolvidas primeiro, por exemplo, as issues de alta complexidade devem ser prioridade, porém, talvez seja necessário quebrar uma issue em mais issues menores, para melhor manutenção, e melhora no tempo médio de resolução da mesma.

### Métrica para ver a redução de código duplicado
- Essa métrica serve para medir o quanto a equipe está sendo eficaz ao reduzir o código duplicado em um projeto. A redução de código duplicado é um indicador de qualidade e manutenção, pois menos duplicações resultam em código mais limpo, modular e reutilizável.
- A fórmula usada para medir o percentual dessa métrica é: ((Quantia de código duplicado inicialmente - Quantia de código duplicado atualmente) / Quantia de código duplicado inicialmente) x 100
- A informação sobre a quantidade de código duplicado no sistema é provida a partir da análise do SonarCloud.
- O objetivo dessa métrica é focar na melhoria do código, mantendo um código com menos duplicações, mais limpo e mais fácil de fazer a manutenção.
- Um exemplo de uso dessa métrica seria, pegar o valor que mostra na parte de código duplicado do SonarCloud no início da sprint (por exemplo, o valor mostrado era 10%), e no fim da sprint pegar o valor novamente (por exemplo, o valor mostrado é 5%), com isso, é possível aplicar a fórmula: ((10-5)/10) x 100, que dá o valor de de 50, ou seja, houve uma melhora de 50% em relação a redução do código duplicado no projeto.
- Em relação a quantia de código duplicado, a responsabilidade é da equipe inteira, e não só de um desenvolvedor específico. É importante que a equipe tenha padrões para estabelecer o que será feito e quanto será feito com código duplicado. Em primeiro lugar, a equipe deve ter regras que digam um limite máximo aceitável de duplicação no código. Se ultrapassar esse valor, é necessário tomar um plano de ação.
- Se caso foi achado que tem uma porcentagem de duplicação no código que ultrapasse o limite estabelecido como aceitável, o que deveria ser feito é:
  - Utilizar o SonarCloud pra ver onde no código está as duplicações;
  - Ver qual o impacto dessas duplicações, ou seja, ver qual a severidade, se é crítica ou não;
  - Após identificar qual é o problema, é preciso agora, que a equipe trabalhe em cima disso para resolver o problema, uma das soluções pra isso, seria dividir a tarefa em pequenas refatorações ao longo da Sprint, que seria responsabilidade de toda a equipe;
   - Conforme as refatorações forem ocorrendo, é preciso medir para ver se realmente está tendo uma melhora ou não

### Métrica de frequência de falhas no Quality Gate
- Essa métrica serve para avaliar a consistência da equipe ao cumprir os critérios de qualidade estabelecidos no Quality Gate, ela mede a porcentagem de commits que não atenderam aos padrões de qualidade definidos, como cobertura de testes, complexidade de código, duplicações, e outros critérios configurados no Quality Gate. 
- A fórmula para calcular essa métrica é: Número de commits com falhas no Quality Gate / Número total de commits do período analisado x 100
- É possível ver se o commit passou pelo Quality Gate tanto pela própria plataforma do SonarQube, quanto pelo Github, que mostra o sucesso ou não da pipeline. 
- Um exemplo de uso dessa métrica é, em uma sprint, houveram 80 commits, e dentro desses 80 commits, 40 não passaram pelo Quality Gate, então, aplicando a fórmula: 80/40 x 100, é possível ver que 50% dos commits não passaram pelo teste de qualidade de código. Essa informação é valiosa para a equipe discutir sobre como esses problemas estão surgindo e se está havendo alguma evolução nessa porcentagem.
- Após calcular a métrica de frequência de falhas no Quality Gate, a equipe pode comparar o valor obtido com um limite previamente estabelecido, que deve ser determinado com base nas metas de qualidade e nos critérios configurados no Quality Gate.
- Se a frequência de falhas estiver abaixo ou dentro do limite estabelecido, isso indica que a equipe está cumprindo os padrões de qualidade esperados. Nesse cenário, o foco pode ser manter as práticas atuais e continuar monitorando a métrica para assegurar a consistência. Se não estiver dentro do limite, é um indicativo de que as práticas atuais de desenvolvimento e validação não estão atendendo aos critérios estabelecidos. As ações que podem ser tomadas incluem:
  - Revisar os critérios do Quality Gate, para ver se os critérios configurados são realistas e atingíveis, ou se precisam de ajustes para refletir melhor o contexto do projeto.
  - Acompanhar de perto os commits: Realizar revisões mais frequentes dos commits para detectar padrões de falhas e atuar de forma proativa.

### Métrica para ver a severidade das issues
- Essa métrica mede a proporção de problemas graves (alta severidade) em relação ao total de problemas detectados no código, ajudando a equipe a priorizar os esforços de correção com base no impacto na qualidade e segurança do software.
- A fórmula para calcular essa métrica é: Issues com alta severidade / Total de issues x 100
- No SonarQube/SonarCloud, a severidade dos problemas é atribuída automaticamente durante a análise do código, com categorias como Blocker, Critical, Major, Minor, e Info. Problemas graves normalmente estão nas categorias Blocker e Critical.
- Um exemplo prático dessa métrica é,  em uma análise de código, foram detectados 120 problemas, sendo 8 classificados como Blocker e 10 como Critical, totalizando 18 problemas graves. Aplicando a fórmula: 18/120 x 100, é possível ver que 15% das issues são categorizadas como graves.
- Essa métrica é útil para ver a saúde do projeto, ou seja, ver se o projeto possue muitos problemas graves ou não, e também para ver a evolução do código conforme as sprint, para fazer comparações para ver se o código melhorou ou não. Após calcular a métrica, o valor obtido deve ser analisado em relação a uma quantia aceitável de issues consideradas graves no sistema. Esse limite pode ser definido com base nas metas de qualidade do projeto, considerando o impacto que problemas graves (Blocker e Critical) têm sobre a manutenção do software.
- Se a proporção de issues graves estiver dentro do limite aceitável, isso indica que o código está sendo desenvolvido e revisado com atenção adequada às questões críticas. Já, se a proporção de issues graves ultrapassar o limite estabelecido, a equipe precisa agir para mitigar os problemas identificados e prevenir recorrências, fazendo algo como: trabalhar fazendo mais revisões de código, focando em análises mais detalhadas nos setores com issues graves, além de criar um fluxo para correção dessas issues, que priorize uma resolução mais rápida e eficiente dessas issues.

## Pipeline de Análise no Github Actions

```yaml
name: SonarCloud Scan

on:
  push:
    branches:
      - develop
  pull_request:
    types: [opened, synchronize, reopened]
    branches:
      - develop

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
          curl -s -u $SONAR_TOKEN: "https://sonarcloud.io/api/qualitygates/project_status?projectKey=Equipe-CodeLand_API-2024.2-Front-End" > /dev/null


```
O código acima define o workflow chamado "SonarCloud Scan", que é acionado sempre que ocorre um push ou pull request na branch especificada. Após ser acionado, o workflow realiza as seguintes etapas: primeiro, ele acessa o código-fonte, configura o ambiente Node.js e prepara o ambiente Java 17, necessário para a execução do SonarScanner. Em seguida, instala as dependências necessárias do projeto. Após essa configuração inicial, o comando npx sonar-scanner executa a análise do código, identificando o projeto através do projectKey no SonarCloud. Finalmente, o workflow verifica o Quality Gate, que avalia a qualidade do código com base nos critérios estabelecidos. Se o código passar no Quality Gate, o status será "OK". Caso contrário, o workflow indicará que ocorreu uma falha.

## Resultados do SonarCloud
  1. Relatórios detalhados, os relatórios ficam disponíveis na interface do SonarCloud, exibindo métricas como bugs, vulnerabilidades, duplicação de código e cobertura de testes.
  2. Histórico de análises, já que todos os commits analisados ficam registrados, permitindo acompanhar a evolução da qualidade do código ao longo do tempo.

## Considerações finais

Os testes com o SonarCloud garantem que o código seja analisado continuamente e que qualquer problema seja identificado e corrigido antes de ser enviado para produção. Esse processo melhora a qualidade do software, reduz riscos e facilita a manutenção do sistema no longo prazo.
