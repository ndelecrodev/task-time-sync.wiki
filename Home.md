## Home

O Spreadsheet Automation Project é uma solução integrada desenvolvida para otimizar a gestão de equipes, centralizar indicadores de produtividade e automatizar o fluxo de acompanhamento de atividades. O sistema resolve o problema comum de descentralização de informações, unindo os dados de tarefas operacionais vindos do Jira com os registros de controle de horas de trabalho da equipe.

### Objetivos do Sistema
* Centralizar os indicadores de desempenho da equipe em uma única interface visual.
* Eliminar o trabalho manual de exportação e tratamento de dados.
* Fornecer visibilidade em tempo real sobre gargalos, atrasos e capacidade operacional.
* Apoiar a tomada de decisão gerencial com base em métricas quantitativas de produtividade.

### Arquitetura Geral
O sistema opera em um modelo descentralizado de duas camadas, garantindo a independência entre a extração e a visualização dos dados.

1. Camada de Processamento (Backend em Python): Executa a autenticação na API do Jira, realiza a extração das tarefas via consultas estruturadas, processa a limpeza dos dados através da biblioteca Pandas e atualiza o arquivo Excel utilizando a biblioteca OpenPyXL.
2. Camada de Visualização (Frontend em Excel): Atua como o motor de cálculo local e interface com o usuário. Utiliza fórmulas nativas para processar os dados brutos inseridos pelo Python e os exibe de forma consolidada no painel principal.