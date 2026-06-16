## Automação

A inteligência de coleta e atualização do ecossistema é centralizada em scripts Python.

### Papel do Python
O backend funciona como um integrador neutro. Ele não realiza cálculos de negócio, limitando-se a garantir que os dados brutos mais recentes do Jira e do controle de ponto estejam limpos e posicionados nas abas corretas do arquivo Excel.

### Mecanismo de Atualização Automática
O processo utiliza o motor OpenPyXL para abrir o arquivo Excel em segundo plano, limpar as linhas antigas das abas BASE_TAREFAS e BASE_HORAS, e inserir os blocos de dados atualizados. As abas DASHBOARD e CALCULOS permanecem intactas, preservando suas fórmulas, gráficos e formatações, que passam a ler os novos dados imediatamente após a abertura do arquivo pelo usuário.