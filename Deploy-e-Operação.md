## Rodando Localmente

1. Instala o Poetry (python-poetry.org).
2. poetry install (dependencias de producao) ou poetry install --extras dev (inclui pytest, pylint, black, para desenvolvimento).
3. Copia .env.example para .env e preenche as credenciais (Jira, Clockify, Backblaze B2, Postgres/Supabase, Sentry, Better Stack).
4. poetry run task-time-sync

## Testes e Qualidade

poetry run pytest, poetry run pylint src/, poetry run black --check src/ tests/. Os tres rodam automaticamente em todo push/pull request para main, via GitHub Actions, com cobertura reportada ao Codecov.

## Producao

O pipeline roda agendado via GitHub Actions (workflow separado do de teste), uma vez por dia. As credenciais ficam como secrets do repositorio, nunca em arquivo .env na maquina de execucao. Tambem pode ser disparado manualmente pela aba Actions do GitHub.

Merge em main exige pull request com o workflow de teste passando; push direto nao e permitido.