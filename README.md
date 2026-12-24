# k3s

[Русская версия](README_RUS.md)

GitOps repository of the as-platform K3s cluster. Argo CD applies everything described here, so the cluster matches Git.

## Quickstart

You need kubectl with access to the cluster. Check a manifest from `argocd/` before you push it:

```bash
kubectl apply --dry-run=server -f argocd/projects/infra.yaml
```

## Features

- **App-of-apps:** `bootstrap/root-app.yaml` brings up everything else.
- **Self-management:** Argo CD updates itself.
- **Secrets:** OpenBao stores them, External Secrets delivers them.

## Usage

To add a component, create `infra/<name>/` with a chart and merge it into main. Argo CD deploys it.

## Structure

```text
.
├── bootstrap/root-app.yaml   # root Application (app-of-apps)
├── argocd/
│   ├── projects/             # AppProject
│   └── appsets/              # ApplicationSet
├── infra/<name>/             # an infrastructure component (wrapper chart)
├── apps/<app>/               # an application's values.yaml and catalog-info.yaml
├── catalog/                  # all.yaml, groups.yaml for Backstage
└── renovate.json             # automatic chart version updates
```

## License

[MIT](LICENSE)
