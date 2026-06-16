## Integração com Jira

A comunicação com o software de gestão de projetos ocorre através de requisições diretas, eliminando processos de exportação manual de arquivos CSV.

### Funcionamento da Integração
O script Python utiliza uma biblioteca de conexão para se autenticar nos servidores do Jira usando um token de acesso seguro. Uma vez autenticado, o script executa uma consulta JQL (Jira Query Language) configurada para extrair apenas o escopo de tarefas do projeto desejado. Os dados retornados em formato estruturado são mapeados e limpos pelo Pandas antes de serem inseridos no Excel.

### Campos Mapeados do Jira
A integração captura os metadados nativos do Jira e os converte para a estrutura local:
* Chave da tarefa (Key) mapeada para o id.
* Resumo (Summary) mapeado para o titulo.
* Usuário atribuído (Assignee) mapeado para o responsavel.
* Nível de prioridade (Priority) traduzido para a escala interna.
* Estado (Status) mapeado diretamente para o monitoramento de fluxo.