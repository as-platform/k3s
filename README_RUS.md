# k3s

[English version](README.md)

GitOps-репозиторий K3s-кластера as-platform. Argo CD применяет всё описанное здесь, поэтому кластер совпадает с Git.

## Быстрый старт

Нужен kubectl с доступом к кластеру. Проверьте манифест из `argocd/` перед push:

```bash
kubectl apply --dry-run=server -f argocd/projects/infra.yaml
```

## Возможности

- **App-of-apps:** `bootstrap/root-app.yaml` поднимает всё остальное.
- **Самоуправление:** Argo CD обновляет сам себя.
- **Секреты:** OpenBao хранит, External Secrets доставляет.

## Использование

Чтобы добавить компонент, создайте `infra/<name>/` с чартом и влейте в main. Argo CD его развернёт.

## Структура

```text
.
├── bootstrap/root-app.yaml   # корневое Application (app-of-apps)
├── argocd/
│   ├── projects/             # AppProject
│   └── appsets/              # ApplicationSet
├── infra/<имя>/              # компонент инфраструктуры (обёртка-чарт)
├── apps/<app>/               # values.yaml и catalog-info.yaml приложения
├── catalog/                  # all.yaml, groups.yaml для Backstage
└── renovate.json             # автообновление версий чартов
```

## Лицензия

[MIT](LICENSE)
