A comunicacao com as duas ferramentas acontece via API, sem exportacao manual de arquivo.

## Jira

O pipeline autentica com um token de API e roda uma consulta JQL configuravel (JIRA_JQL), com paginacao. Os dados retornados sao validados com Pydantic antes de seguir para o Excel e o Postgres; uma issue com campo fora do esperado (por exemplo, uma prioridade nao mapeada) e descartada com aviso, nao derruba a sincronizacao inteira.

### Campos Mapeados do Jira

* key -> id
* fields.summary -> titulo
* fields.assignee.displayName (ou e-mail, quando disponivel) -> responsavel, resolvido para um nome canonico via o cadastro em DIM_FUNCIONARIO
* fields.priority.name -> prioridade
* fields.status.name -> status
* Campo customizado configurado em JIRA_CUSTOMFIELD_AREA -> area
* fields.issuetype.name -> tipo
* fields.labels -> etiquetas

## Clockify

Para cada usuario do workspace, o pipeline busca os apontamentos de hora via API, com paginacao por cabecalho Last-Page. Um apontamento com timer ainda ativo (duracao nula) e ignorado nessa execucao e recolhido depois.

O e-mail de cada apontamento e resolvido para o mesmo nome canonico usado no lado do Jira, via o cadastro em DIM_FUNCIONARIO. E assim que uma pessoa aparece como uma so, mesmo usando e-mails diferentes nas duas ferramentas.