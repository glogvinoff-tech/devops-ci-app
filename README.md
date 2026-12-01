# devops-ci-app

Учебное Flask-приложение для практической работы № 10.

CI проверяет код с помощью Pylint и pytest, собирает Docker-образ и проверяет его запуск.
GHCR получает теги `latest` и полного SHA при push в `main`.

- Проверка жизнеспособности: `/health`.
- Образ: `ghcr.io/glogvinoff-tech/devops-ci-app`.
- Workflow: `.github/workflows/ci.yml`.
