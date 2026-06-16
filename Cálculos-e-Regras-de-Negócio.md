## Cálculos e Regras de Negócio

Todas as métricas gerenciais são geradas de forma automática na aba de cálculos do Excel, seguindo definições padronizadas de negócio.

### Critério de Conclusão
Uma tarefa é considerada concluída e computada para as métricas de entrega apenas se o campo data_conclusao estiver preenchido com uma data válida. Status textuais isolados não determinam a conclusão no motor de cálculo.

### Identificação de Atraso
O sistema realiza uma validação lógica diária. Se a data limite (prazo) for menor que a data atual e a tarefa não possuir o campo data_conclusao preenchido, ela recebe automaticamente a marca de atrasada.

### Fórmulas Aplicadas
O sistema utiliza duas fórmulas fundamentais para a análise de eficiência:

A produtividade mede a eficiência de entrega por tempo investido:
Produtividade = Tarefas Concluídas / Horas Trabalhadas

O percentual de conclusão mede o avanço geral do escopo mapeado:
Percentual de Conclusão = Tarefas Concluídas / Total de Tarefas