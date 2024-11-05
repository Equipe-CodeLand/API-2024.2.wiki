<br id="inicio">

<h1 align="center">DEVOPS</h1>

<span id="sobre">

### :bookmark_tabs: Rastreabilidade de requisitos:
<p>
A rastreabilidade de requisitos permite monitorar cada requisito ao longo do ciclo de desenvolvimento, ligando-os diretamente às atividades de implementação e validação. No nosso projeto, cada requisito é identificado por um nome e um ID único. Para garantir rastreabilidade, todo commit deve seguir o padrão - R: N, onde R representa "Requisito" e N é o número do requisito. 
</p>

**Exemplo:**

Para o requisito número 4, o commit ficaria:
```bash
git commit -m "✨ feat: Funcao de criacao de usuario - R:4"
```

<h2>Benefícios</h2>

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

# Processo de Criação de Tarefas

As tarefas são criadas a partir de requisitos previamente identificados. Cada tarefa deve conter:

- **Nome**: Descreve claramente o que a tarefa se propõe a realizar.
- **Objetivo**: Define o propósito da tarefa, detalhando o que deve ser alcançado.
- **Critério de Aceitação**: Especifica as condições que a tarefa precisa cumprir para ser considerada completa e validada.

### Identificação das Tarefas

Para manter um vínculo entre as tarefas e seus requisitos, cada tarefa recebe uma referência ao requisito correspondente no seu nome. Esse padrão é seguido utilizando o formato `R:N`, onde `N` representa o número do requisito associado.

### Estimativa de Esforço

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

