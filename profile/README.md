<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/calada-cloud/.github/main/profile/assets/banner-dark.svg">
  <img src="https://raw.githubusercontent.com/calada-cloud/.github/main/profile/assets/banner-light.svg" alt="Calada, the open source internal cloud" width="100%">
</picture>

<br>

Calada is a cloud that your infrastructure team installs on its own Kubernetes cluster. The other teams then create the databases, file storage and applications they need, without opening a ticket, within the quota they were given.

> [!WARNING]
> **Calada is in early development.** Do not store important data in it: databases are not backed up yet.

<img src="https://raw.githubusercontent.com/calada-cloud/.github/main/profile/assets/console.png" alt="A project in the Calada console: its services, the remaining quota and the latest changes" width="100%">

<p align="center"><sub>The console, with sample data. Its interface is in French for now.</sub></p>

## Services

| | Service | Repository | Status |
|:-:|---|---|---|
| <img src="https://raw.githubusercontent.com/calada-cloud/.github/main/profile/assets/db.svg" width="24" alt=""> | **PostgreSQL databases** | [`granit`](https://github.com/calada-cloud/granit) | Early version |
| <img src="https://raw.githubusercontent.com/calada-cloud/.github/main/profile/assets/storage.svg" width="24" alt=""> | **File storage** | `gres` | Planned |
| <img src="https://raw.githubusercontent.com/calada-cloud/.github/main/profile/assets/app.svg" width="24" alt=""> | **Applications** | `basalte` | Planned |

## How it works

```mermaid
flowchart LR
    console[Console] -.-> api[API]
    api -->|checks the quota,<br>creates the resource| k8s[(Kubernetes)]
    kubectl[kubectl] --> k8s
    k8s <-->|watches,<br>reports status| granit[granit]
    granit --> pg[PostgreSQL]
```

<sub>Dotted line: not connected yet. The console still runs on in-memory data.</sub>

A project is a namespace, and a service is a Kubernetes resource. This is all it takes to ask for a database:

```yaml
apiVersion: calada.cloud/v1alpha1
kind: Postgres
metadata:
  name: boutique-db
  namespace: boutique
spec:
  version: "18"
  resources:
    cpu: "2"
    memory: 4Gi
    storage: 50Gi
```

- **Quotas belong to teams.** The API refuses a database that does not fit in what the team has left.
- **Kubernetes is the source of truth.** A database created with `kubectl` is listed and counted like the others.
- **Changes are written to an audit log,** including the ones that were refused.

## Repositories

| Repository | What it does | Built with |
|---|---|---|
| [`contracts`](https://github.com/calada-cloud/contracts) | The resources, rules and HTTP API that everything else follows | OpenAPI, CRDs |
| [`api`](https://github.com/calada-cloud/api) | Teams, projects, quotas and audit log | Rust |
| [`granit`](https://github.com/calada-cloud/granit) | The operator that runs PostgreSQL, on top of [CloudNativePG](https://cloudnative-pg.io) | Rust |
| [`console`](https://github.com/calada-cloud/console) | The web console | TypeScript, React |

## Try it

- **Start a database on your machine:** follow the [`granit` quick start](https://github.com/calada-cloud/granit#quick-start). You need Docker, k3d and kubectl.
- **Look around the console:** clone [`console`](https://github.com/calada-cloud/console), then run `pnpm install` and `pnpm dev`.

Everything is licensed under Apache 2.0.
