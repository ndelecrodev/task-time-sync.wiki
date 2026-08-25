O **task-time-sync** e um pipeline Python que sincroniza tarefas do Clickup e apontamentos de hora do Clockify. Cada execucao atualiza tres destinos: uma planilha Excel, um banco Postgres hospedado no Supabase, e alertas de prazo no Microsoft Teams. Um dashboard web separado (quimia-dashboard) le o mesmo Postgres para dar ao time uma visao em tempo real, sem depender de abrir a planilha.

## Objetivos do Sistema

* Unir tarefas do Clickup e horas do Clockify numa unica fonte, sem exportacao manual.
* Manter historico completo: nada e apagado. Uma tarefa que some do Clickup e arquivada, nao removida.
* Avisar o time no Teams antes que um prazo seja perdido.
* Dar visibilidade em tempo real via um dashboard web, sem depender de quem abriu a planilha por ultimo.

## Arquitetura Geral

O sistema tem tres camadas.

**Coleta (Python)**: autentica no Clickup e no Clockify, busca dado bruto, valida com Pydantic e grava nos dois destinos de armazenamento. Roda uma vez por dia, agendado via GitHub Actions.

**Armazenamento**, em paralelo, com o mesmo dado nos dois lados:
* A planilha Excel, que tambem guarda o cadastro editavel de colaboradores (nome, e-mail, area) e as proprias formulas de calculo.
* O Postgres/Supabase, schema relacional consultado pelo dashboard web, com controle de acesso via Row Level Security.

**Visualizacao**: a propria planilha (abas CALCULOS, INDICADORES, GRAFICOS) e o dashboard web, que le direto do Postgres.

## Projetos Relacionados

* **quimia-dashboard**: o site que le este mesmo Postgres, sem nunca escrever nele.
* **task-time-sync-docs**: documentacao tecnica mais detalhada (arquitetura, modelo de dados, decisoes de design), publicada em https://ndelecrodev.github.io/task-time-sync-docs/