# web-app

Django-застосунок. Push у `main` запускає CI: образ іде в ECR, а новий тег записується в репозиторій `manifests`.

## Налаштування CI

Settings → Secrets and variables → Actions:

| Тип | Назва | Значення |
|---|---|---|
| Variable | `AWS_ROLE_ARN` | output `github_actions_role_arn` з `infra` |
| Variable | `MANIFESTS_REPO` | `your-user/manifests` |
| Secret | `MANIFESTS_TOKEN` | fine-grained токен лише на `manifests`, Contents: Read and write |

`ECR_REPOSITORY` і `AWS_REGION` у workflow мають збігатися з `infra`.

## Змінні середовища

`POSTGRES_HOST`, `POSTGRES_PORT`, `POSTGRES_DB`, `POSTGRES_USER`, `POSTGRES_PASSWORD`,
`DJANGO_SECRET_KEY`, `DJANGO_ALLOWED_HOSTS`, `DJANGO_DEBUG`.
