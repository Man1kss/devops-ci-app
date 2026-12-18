# devops-ci-app

Практикум DevOps. Flask, Gunicorn, Nginx и Ansible.

`GET /` возвращает версию приложения, `GET /health` проверяет готовность.

Проверки перед слиянием: lint → test → image. Публикация в GHCR выполняется при push в main. Каждый образ получает тег полного SHA коммита.
