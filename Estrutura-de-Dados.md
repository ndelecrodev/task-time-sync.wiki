## Estrutura de Dados

O banco de dados local no Excel é normalizado e dividido em abas específicas para evitar a redundância de informações.

### BASE_TAREFAS
Contém o histórico e o estado atual de todas as atividades extraídas do gerenciador de projetos.
* id: Código identificador único da tarefa no Jira.
* titulo: Nome descritivo da atividade.
* responsavel: Identificação do colaborador alocado.
* area: Setor ou especialidade da tarefa.
* prioridade: Grau de criticidade da demanda.
* status: Etapa atual do fluxo de trabalho.
* data_inicio: Registro de quando o trabalho foi iniciado.
* prazo: Data limite original para a entrega.
* data_conclusao: Registro de finalização da atividade.
* dias_restantes: Contador numérico até a data limite.
* atrasado: Indicador binário de atraso.
* status_prazo: Classificação textual do status do cronograma.

### BASE_HORAS
Repositório focado no apontamento temporal da equipe.
* funcionario: Nome do profissional.
* data: Dia em que o trabalho foi realizado.
* horas: Volume de tempo dedicado neste registro.

### DIM_FUNCIONARIOS
Tabela dimensional com dados cadastrais e de estrutura dos colaboradores, utilizada para criar relacionamentos com as bases de tarefas e horas sem duplicar informações de texto.