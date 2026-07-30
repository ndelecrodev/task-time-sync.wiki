A sincronizacao inteira roda em Python, agendada via GitHub Actions.

## Papel do Python

O pipeline nao e so um integrador neutro: alem de transportar dado do Jira e do Clockify para o Excel e o Postgres, ele tambem resolve identidade de colaborador (nome canonico a partir de e-mail), decide o que arquivar, e envia alerta de prazo. As regras de negocio propriamente ditas (produtividade, percentual de conclusao) continuam vivendo como formula do Excel e como calculo no dashboard web, nao no Python.

## Mecanismo de Atualizacao

Cada execucao:

1. Baixa a planilha do Backblaze B2.
2. Sincroniza o cadastro de colaboradores e suas areas: le DIM_FUNCIONARIO, DIM_FUNCIONARIO_AREA e FATO_FUNCIONARIO_AREA no Excel e atualiza funcionarios, areas e funcionario_area no Postgres.
3. Busca o Jira, grava em BASE_TAREFAS/DETALHES_TAREFA/DIM_ETIQUETAS/FATO_TAREFA_ETIQUETA e nas tabelas equivalentes do Postgres. Tarefas que sumiram do Jira sao marcadas como arquivadas nos dois destinos, nunca apagadas.
4. Busca o Clockify, grava em BASE_HORAS e na tabela horas.
5. Sobe a planilha atualizada de volta ao B2.
6. Avalia quais tarefas estao perto do prazo ou atrasadas e envia alerta ao Teams, roteado por area.
7. Envia um heartbeat ao Better Stack, so alcancado se todos os passos anteriores tiverem terminado sem erro.

As abas CALCULOS, INDICADORES e GRAFICOS nunca sao escritas pelo Python: sao formula e grafico nativos do Excel, que recalculam sozinhos a partir do que o Python grava em BASE_TAREFAS/BASE_HORAS/DIM_FUNCIONARIO.

Uma falha numa etapa nao derruba as outras: Jira e Clockify sao sincronizados em blocos isolados, cada um com seu proprio tratamento de erro.