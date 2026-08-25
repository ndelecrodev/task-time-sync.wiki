Existem duas formas de visualizar os dados do projeto: dentro da propria planilha Excel (abas CALCULOS, INDICADORES e GRAFICOS) e no dashboard web (quimia-dashboard), que le direto do Postgres/Supabase e nao depende de ninguem ter a planilha aberta.

## KPIs Principais

* Tarefas totais / concluidas / abertas / atrasadas: contagem por colaborador, excluindo tarefas arquivadas (que sairam do clickup).
* Horas apontadas: soma do Clockify por colaborador ou por periodo.
* Produtividade: tarefas concluidas dividido por horas apontadas.
* Status geral do projeto: contagem de tarefas por status do fluxo de trabalho (Backlog, To Do, In Progress, Code Review, Testing, Done).

## Graficos Disponiveis

* Tarefas por funcionario, empilhado por concluidas/abertas/atrasadas.
* Horas por funcionario.
* Produtividade por funcionario.
* Tarefas por area.
* Tarefas por status de prazo (concluida, atrasada, no prazo, sem prazo).
* Horas registradas por mes.

No dashboard web, cada grafico existe tanto na visao de uma pessoa quanto na visao do projeto inteiro, e a tabela de detalhamento pode ser exportada em CSV ou Excel.

## Como Interpretar os Dados

Produtividade baixa combinada com muitas horas apontadas costuma indicar tarefa mais complexa do que o esperado, nao necessariamente baixo desempenho.

Uma tarefa que desaparece do Clickup (fechada fora de escopo, movida, apagada) e arquivada, nao removida. Ela some do dashboard web e para de contar nas metricas de CALCULOS, mas continua existindo tanto no Postgres quanto na planilha, para consulta futura.