## Deploy e Operação

O sistema pode ser executado em ambiente de desenvolvimento local ou configurado para rodar em estruturas de nuvem para atualizações agendadas.

### Como Executar Localmente
1. Instalar o Python na versão estável atual.
2. Instalar as dependências do projeto executando o gerenciador de pacotes para Pandas e OpenPyXL.
3. Configurar as variáveis de ambiente locais contendo o endereço do servidor Jira, o e-mail de usuário e o token de API gerado na plataforma.
4. Executar o script principal de integração para iniciar a coleta e atualização da planilha local.

### Como Configurar na Nuvem
Para automação completa sem dependência de hardware local, os scripts podem ser hospedados em serviços de nuvem. O pipeline pode ser configurado em ambientes como GitHub Actions ou AWS Lambda, utilizando um disparador cronometrado para rodar a integração em horários específicos, salvando a planilha final atualizada em um repositório compartilhado ou serviço de armazenamento em nuvem de acesso da equipe.