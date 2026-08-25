As metricas sao geradas automaticamente, tanto na aba CALCULOS do Excel (por formula) quanto no dashboard web (calculado no navegador a partir do que o Postgres devolve). As duas fontes seguem a mesma regra de negocio.

## Criterio de Conclusao

Uma tarefa conta como concluida quando o campo data_conclusao esta preenchido. O texto do status nao decide isso sozinho.

## Identificacao de Atraso

Uma tarefa e atrasada quando prazo e anterior a data atual e data_conclusao esta vazio. As duas condicoes precisam ser verdadeiras ao mesmo tempo: uma tarefa concluida depois do prazo nao conta como atrasada nas metricas atuais, embora tenha sido entregue fora do prazo original.

## Tarefas Arquivadas

Uma tarefa cujo arquivada_em esta preenchido (porque ela saiu do resultado da busca ao Clickup) e excluida de toda metrica: total, concluidas, abertas e atrasadas. O motivo e evitar que uma tarefa que nao existe mais continue contaminando as estatisticas de produtividade de alguem.

## Formulas Aplicadas

Produtividade = tarefas concluidas / horas trabalhadas

Percentual de conclusao = tarefas concluidas / total de tarefas