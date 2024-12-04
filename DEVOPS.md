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
5. Execução de pipelines de CI e de Teste de Integração no GitHub Actions.
6. Revisão de código por outros membros da equipe.
7. Mesclagem do código com a branch “main” após a aprovação e sucesso no processo de CI.
8. Execução do deploy automático após a mesclagem com a branch “main”.

## **Significado e Resolução de Erros no Processo de CI**

Após cada commit, o desenvolvedor deve aguardar o término das pipelines e caso ocorram erros na pipeline de CI, seguir as instruções abaixo:

- **Erro na Instalação de Dependências**: Indica problemas com pacotes ou versões conflitantes.
  - **Solução**: Revisar o `package.json` e garantir que as versões sejam compatíveis. Verificar logs detalhados e tentar reinstalar as dependências.

- **Erro de Linting**: Aponta problemas de formatação ou violações das regras de codificação.
  - **Solução**: Corrigir o código seguindo os padrões estabelecidos pelo linter (ESLint) e reexecutar a pipeline.

- **Erro na Build**: Indica que o projeto não pôde ser compilado devido a problemas de código ou configuração.
  - **Solução**: Analisar os logs para identificar a causa, verificar dependências e ajustar os arquivos de configuração se necessário.

## **Comunicação entre a Equipe**

Optamos pelo **WhatsApp** como nossa ferramenta de comunicação principal devido à sua simplicidade e praticidade. Ele permite uma **comunicação rápida e eficiente** entre todos os membros da equipe, facilitando a **troca de informações e a resolução de dúvidas em tempo real**. Além disso, a maioria de nós já utiliza o WhatsApp no dia a dia, o que torna a **adaptação ainda mais fácil**.

Para garantir que todas as informações importantes estejam acessíveis a todos, criamos uma **descrição detalhada** do grupo com **links para nossa documentação** DevOps, **padrões de commit**, **exemplos de rotas** e **outras diretrizes**. Dessa forma, os membros da equipe podem consultar essas informações a qualquer momento, sem precisar procurar por elas em diferentes locais.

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

O deploy automático permite o sistema ser constantemente atualizado em um ambiente de produção, sem intervenção manual, através de uma série de etapas que automatizam o deploy desta nova versão. Essa abordagem garante que as atualizações sejam aplicadas com rapidez e consistência, reduzindo o tempo de entrega e o risco de erros manuais. Fornecendo ao cliente a versão estável mais recente do produto em seu ambiente de produção.

## **Resumo do Processo**

A cada nova versão estável da branch ‘main’, a interface e os serviços criam uma nova imagem Docker do repositório/serviço e enviam para o Docker Hub. Após a atualização da imagem, uma instância EC2 da AWS será responsável por baixar a nova imagem e atualizar os containers.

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
name: Deploy - Front-end

on:
  push:
    branches:
      - main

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
name: Deploy - Back-end

on:
  push:
    branches:
      - main

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout do Código
        uses: actions/checkout@v2

      - name: Login no Docker Hub
        run: echo "${{ secrets.DOCKERHUB_TOKEN }}" | docker login -u velipefieira--password-stdin    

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
# :bookmark_tabs: **Testes:**
Para acessar à wiki de testes com toda a documentação relacionada aos mesmo dentro do projeto <a href="https://github.com/Equipe-CodeLand/API-2024.2/wiki/DEVOPS-%E2%80%90-Testes">acesse aqui!</a>

# :bookmark_tabs: **Banco de Dados:**

Este documento descreve o processo de versionamento e gerenciamento de backups do banco de dados utilizando Google Cloud e Firebase CLI. Ele cobre desde a configuração inicial até a execução de comandos específicos para backup e restauração.
Os backups são armazenados na Google Cloud dentro de um bucket específico para eles, onde só poderão ser gerenciados e restaurados utilizando as rotas de backup definidas no backend e utilizando a instância local do banco de dados, através do Firebase CLI. 

## **Etapas do Processo**

O primeiro passo é iniciar a instancia local do Firebase CLI, utilizando o comando:
```
firebase emulators:start
```
Após a inicialização da instância local do banco, ele estará rodando na porta http://127.0.0.1:4000/. 

Com a instância local inicializada, podemos gerenciar os backups pelas rotas definidas no backend, seguindo a ordem "listar, baixar e restaurar"

### Listar Backup
Primeiro listamos os backups para que ele seja escolhido manualmente, através do endpoint:
```yaml
GET backup/listar-backups
```
Exemplo de resposta esperada:
```yaml
[
  "backups/exemplo_backup.json",
]
```

### Baixar Backup
Após a listagem, o backup precisa ser baixado antes de ser restaurado, para isso é preciso passar o nome do backup escolhido no Body e utilizar o endpoint:
```yaml
POST backup/baixar-backups
Content-Type: application/json
```

Body:
```yaml
{
  "backupFileName": "exemplo_backup.json"
}
```
O arquivo será baixado dentro da pasta de backups no backend.

### Restaurar backup
Após o backup ser baixado, ele já pode ser restaurado na instância local. É preciso colocar o nome do backup que foi baixado no Body e utilizar o endpoint:
```yaml
POST backup/restore-backups
Content-Type: application/json
```

Body:
```yaml
{
  "backupFileName": "exemplo_backup.json"
}
```
Resposta:
```yaml
{
  "message": "Backup restaurado com sucesso a partir do arquivo exemplo_backup.json!"
}
```
Após a restauração do backup, a instância local já está pronta para ser utilizada.




# :bookmark_tabs: Monitoramento

Este projeto configura um sistema de monitoramento utilizando o **Prometheus** e **Grafana** e regras de alertas específicas para garantir a saúde e o desempenho adequado da infraestrutura do servidor. As métricas monitoradas incluem CPU, carga do sistema, memória, swap e espaço em disco.

## Visão Geral

O **Prometheus** é uma ferramenta de monitoramento e alerta open-source que coleta e armazena métricas em tempo real. Ele é amplamente utilizado para monitorar servidores, containers, e outras infraestruturas em tempo real. O Prometheus coleta dados de suas instâncias e, com base em regras configuradas, envia alertas para que os administradores de sistema possam agir proativamente.

### Componentes principais do sistema:
- **Prometheus**: Coleta e armazena as métricas.
- **Alertmanager**: Gerencia os alertas e os envia para canais como e-mail, Slack ou outras plataformas.
- **Node Exporter**: Exporta métricas de sistemas operacionais, como CPU, memória, disco e rede.
- **Grafana**: gera dashboards com base nas metricas armazenadas pelo Prometheus

## Como Funciona o Monitoramento

### Instalação e Configuração:

---

## Requisitos
- **Sistema operacional**: Ubuntu 22.04 LTS
- **Privilégios**: Acesso root ou um usuário com privilégios `sudo`
- **Conexão**: Necessário acesso à internet

---


## Passo 1: Instalar o Prometheus

1. **Atualizar pacotes**  
   ```bash
   sudo apt update -y
   ```
2. **Criar o usuário Prometheus**
    ```bash
   sudo useradd --no-create-home --shell /bin/false prometheus
   ```
3. **Criar diretórios de configuração e dados**

    ```bash
    sudo mkdir /etc/prometheus
    sudo mkdir /var/lib/prometheus
    sudo chown prometheus:prometheus /var/lib/prometheus
    ```
4. **Baixar e extrair o Prometheus**
    ```bash
    cd /tmp
    wget https://github.com/prometheus/prometheus/releases/download/v2.46.0/prometheus-2.46.0.linux-amd64.tar.gz
    tar -xvf prometheus-2.46.0.linux-amd64.tar.gz
    cd prometheus-2.46.0.linux-amd64    
    ```
5. **Mover arquivos de configuração e binários**

    ```bash
    sudo mv console* /etc/prometheus
    sudo mv prometheus.yml /etc/prometheus
    sudo chown -R prometheus:prometheus /etc/prometheus
    sudo mv prometheus /usr/local/bin/
    ```
6. **Configurar o serviço Prometheus**
Crie o arquivo de serviço com:

    ```bash 
    sudo nano /etc/systemd/system/prometheus.service
    ```
Cole o seguinte conteúdo no arquivo:

    ```bash
    [Unit]
    Description=Prometheus
    Wants=network-online.target
    After=network-online.target

    [Service]
    User=prometheus
    Group=prometheus
    Type=simple
    ExecStart=/usr/local/bin/prometheus \
        --config.file /etc/prometheus/prometheus.yml \
        --storage.tsdb.path /var/lib/prometheus/ \
        --web.console.templates=/etc/prometheus/consoles \
        --web.console.libraries=/etc/prometheus/console_libraries

    [Install]
    WantedBy=multi-user.target
    ```

7. **Salvar e ativar o serviço**

    ```bash
    sudo systemctl start prometheus
    sudo systemctl enable prometheus
    sudo systemctl status prometheus
    ```

8. **acessar no seu navegador**
http://<ip_da_maquina>:9090


## Passo 2: Instalar o Node Exporter
1. **Baixar e extrair o Node Exporter**  
   ```bash
    cd /tmp
    wget https://github.com/prometheus/node_exporter/releases/download/v1.6.1/node_exporter-1.6.1.linux-amd64.tar.gz
    sudo tar xvfz node_exporter-*.*-amd64.tar.gz
    sudo mv node_exporter-*.*-amd64/node_exporter /usr/local/bin/
   ```

2. **Criar o usuário Node Exporter**
    ```bash
    sudo useradd -rs /bin/false node_exporter    
    ```
3. **Configurar o serviço Node Exporter**
Crie o arquivo com:

    ```bash
    sudo nano /etc/systemd/system/node_exporter.service
    ```
Cole o seguinte conteúdo:

    ```bash
    [Unit]
    Description=Node Exporter
    After=network.target

    [Service]
    User=node_exporter
    Group=node_exporter
    Type=simple
    ExecStart=/usr/local/bin/node_exporter

    [Install]
    WantedBy=multi-user.target
    ```
4. **Salvar e ativar o serviço**

    ```bash
    sudo systemctl daemon-reload
    sudo systemctl start node_exporter
    sudo systemctl enable node_exporter
    sudo systemctl status node_exporter
    ```


5. **Adicionar o Node Exporter no Prometheus**
Edite o arquivo de configuração do Prometheus:

    ```bash
    sudo nano /etc/prometheus/prometheus.yml
    ```

    ```- job_name: 'Node_Exporter'
        scrape_interval: 5s
        static_configs:
            - targets: ['<ip_da_maquina>:9100']
    ```

6. **Reiniciar o Prometheus**
    ```bash
    sudo systemctl restart prometheus
    ```

## Passo 2: Instalar Grafana
1. **Adicionar o repositório Grafana**

    ```bash
    wget -q -O - https://packages.grafana.com/gpg.key | sudo apt-key add -
    sudo add-apt-repository "deb https://packages.grafana.com/oss/deb stable main"
    sudo apt update
    ```
2. **Instalar e ativar o Grafana**

    ```bash
    sudo apt install grafana -y
    sudo systemctl start grafana-server
    sudo systemctl enable grafana-server
    sudo systemctl status grafana-server
    ```

3. **Acessar o Grafana**

    ```bash
    http://<ip_da_maquina>:3000
    ```

    Usuário: admin
    Senha: admin


    No Grafana, clique em Add Data Source e selecione Prometheus.

    Insira a URL do Prometheus, por exemplo: http://<ip_da_maquina>:9090

    Clique em Save & Test para validar.

    Clique no ícone + no menu esquerdo e selecione Import.
   

    Use o ID 14513 para importar um dashboard do Grafana.com.

    Selecione o Prometheus como fonte de dados e clique em Import.

    Agora seu Dashboard está rodando!.

### Regras de Alerta:

- **Alertas de CPU**: Disparam quando o uso da CPU ultrapassa o limite de 90% por um tempo contínuo.
- **Alertas de Carga do Sistema**: Disparam quando a carga do sistema (número de processos que estão esperando para serem executados) atinge um nível insustentável.
- **Alertas de Memória**: Disparam quando a utilização da memória atinge ou ultrapassa 90%.
- **Alertas de Swap**: Disparam quando o uso de swap se torna excessivo, indicando que o sistema está ficando sem memória física.
- **Alertas de Espaço em Disco**: Disparam quando o uso do disco atinge um limite crítico, o que pode levar a falhas no sistema.

## Métricas Monitoradas

### 1. CPU
- **Métrica**: 
    ```prometheus
    avg(rate(node_cpu_seconds_total{mode="user"}[1m])) * 100
    ```
- **Descrição**: Monitora o tempo de CPU usado em modo "usuário", em relação ao tempo total de CPU disponível.
- **Thresholds**:
    - Safe: `avg(rate(node_cpu_seconds_total{mode="user"}[1m])) * 100 < 75`
    - Warning: `avg(rate(node_cpu_seconds_total{mode="user"}[1m])) * 100 >= 75 and < 90`
    - Alert: `avg(rate(node_cpu_seconds_total{mode="user"}[1m])) * 100 >= 90`
  
### 2. Carga do Sistema
- **Métrica**:
    - `node_load1`: Carga média do sistema nos últimos 1 minuto.
    - `node_load5`: Carga média do sistema nos últimos 5 minutos.
    - `node_load15`: Carga média do sistema nos últimos 15 minutos.
- **Thresholds**:
    - Safe: `node_load1 < 1 and node_load5 < 5 and node_load15 < 15`
    - Warning: `node_load1 >= 1 and node_load1 < 2`
    - Alert: `node_load1 >= 2 or node_load5 >= 10 or node_load15 >= 20`

### 3. Memória
- **Métrica**:
    ```prometheus
    (node_memory_MemTotal_bytes - node_memory_MemFree_bytes) / node_memory_MemTotal_bytes * 100
    ```
- **Descrição**: Mede a porcentagem de memória usada no sistema.
- **Thresholds**:
    - Safe: `< 75%`
    - Warning: `>= 75% and < 90%`
    - Alert: `>= 90%`

### 4. Swap
- **Métrica**:
    ```prometheus
    (node_memory_SwapTotal_bytes - node_memory_SwapFree_bytes) / node_memory_SwapTotal_bytes * 100
    ```
- **Descrição**: Mede a porcentagem de swap utilizada.
- **Thresholds**:
    - Safe: `< 25%`
    - Warning: `>= 25% and < 50%`
    - Alert: `>= 50%`

### 5. Espaço em Disco (Root)
- **Métrica**:
    ```prometheus
    (node_filesystem_size_bytes{mountpoint="/"} - node_filesystem_free_bytes{mountpoint="/"}) / node_filesystem_size_bytes{mountpoint="/"} * 100
    ```
- **Descrição**: Mede a porcentagem de uso do espaço em disco da partição root (/).
- **Thresholds**:
    - Safe: `< 75%`
    - Warning: `>= 75% and < 85%`
    - Alert: `>= 85%`

## Como Visualizar os Alertas no Prometheus

1. **Acesse a interface web do Prometheus**:
    - Abra o navegador e digite `http://<ip_do_servidor>:9090`.
    - Clique na aba **"Alerts"** para visualizar os alertas ativos.

2. **Alertmanager**:
    - Caso esteja configurado, o **Alertmanager** irá enviar notificações quando os alertas forem disparados. 
    - Você pode configurá-lo para enviar mensagens via e-mail, Slack, ou outras plataformas de notificação.

## Conclusão

A configuração de monitoramento com o **Prometheus** e as regras de alertas descritas são essenciais para garantir a saúde da infraestrutura de servidores. Monitorar o uso de CPU, memória, swap, carga do sistema e espaço em disco ajuda a identificar e resolver problemas antes que eles afetem a operação do sistema.

Se você estiver utilizando o **Alertmanager** corretamente, será possível receber notificações e agir de forma proativa para resolver os problemas. O objetivo do monitoramento é garantir que o sistema esteja funcionando de forma eficiente e que os administradores possam ser alertados sobre possíveis falhas antes que elas ocorram.
