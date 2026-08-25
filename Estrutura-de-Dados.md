Os dados existem em dois lugares em paralelo: a planilha Excel e o Postgres (Supabase). O pipeline escreve nos dois a cada execucao, um upsert por linha em cada.

## Na Planilha Excel

### BASE_TAREFAS
Uma linha por tarefa do Clickup.

* id: chave da issue no Clickup.
* titulo, responsavel, area, prioridade, status, tipo, criador.
* data_criacao, prazo, data_conclusao, data_atualizacao.
* dias_restantes, atrasado, status_prazo: calculados por formula do Excel, nunca escritos pelo Python.
* arquivada_em: escrito pelo Python quando a tarefa some do Clickup. Unico campo ainda tocado numa linha arquivada; todo o resto fica congelado no ultimo valor conhecido.

### BASE_HORAS
Um apontamento de hora do Clockify por linha: id, funcionario, data, horas.

### DIM_FUNCIONARIO
Cadastro editavel de colaboradores: id_funcionario, nome, jira_email, clockify_email, photo_url. E a unica aba pensada para edicao manual; o resto do arquivo e escrito pela automacao.

### DIM_FUNCIONARIO_AREA / FATO_FUNCIONARIO_AREA
Areas distintas e o vinculo de cada colaborador com uma ou mais areas (relacao N:N).

### DIM_ETIQUETAS / FATO_TAREFA_ETIQUETA
Etiquetas distintas do Clickup e sua associacao com tarefas (N:N).

## No Postgres (Supabase)

Schema definido via SQLAlchemy (ORM), espelhando a planilha, consultado pelo dashboard web:

* funcionarios: identidade de colaboradores, sincronizada de DIM_FUNCIONARIO.
* tarefas: uma linha por tarefa. arquivada_em marca quando ela saiu do Clickup.
* detalhes_tarefa: descricao longa de cada tarefa.
* horas: apontamentos do Clockify.
* etiquetas / tarefa_etiqueta: etiquetas e sua associacao com tarefas.
* areas / funcionario_area: areas e o vinculo N:N com cada colaborador.

Colunas de chave estrangeira para colaborador aceitam nulo quando a pessoa nao pode ser identificada automaticamente.