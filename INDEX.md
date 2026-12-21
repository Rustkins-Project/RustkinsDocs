# Index documentaire Rustkins

Cet index reste à la racine du dépôt. Les sept domaines documentaires sont regroupés sous `docs/` ; les décisions, connaissances, recherches, modèles et schémas restent dans leurs dossiers racine.

Cet index permet de localiser la **documentation officielle**, les **décisions** et les **connaissances**. La source de vérité reste chaque fichier Markdown, en tenant compte de son statut et de sa version de produit.

## Versions et périmètre

- [Roadmap des versions](docs/versions/roadmap.md)
- [Inventaire des fonctionnalités](docs/versions/features.md)
- [V0 — Récapitulatif détaillé](docs/versions/v0/overview.md)
- [V1 — Récapitulatif détaillé](docs/versions/v1/overview.md)

## Spécifications YAML des pipelines

La numérotation des contrats YAML est alignée sur la version du produit qui les introduit. Ces deux versions restent des concepts distincts : une version du produit peut prendre en charge plusieurs contrats YAML.

| Version du produit | Version YAML | Document |
| --- | --- | --- |
| V0 | v0 | [Spécification YAML v0](docs/specifications/pipeline/yaml-v0.md) |
| V1 | v1 | [Spécification YAML v1](docs/specifications/pipeline/yaml-v1.md) |
| V2 | v2 | [Spécification YAML v2](docs/specifications/pipeline/yaml-v2.md) |

## Architecture et conception technique

- [Runtime et cycle de vie de l'exécution](docs/architecture/components/01-runtime-lifecycle.md)
- [Messagerie RabbitMQ](docs/architecture/components/messaging/02-rabbitmq-architecture.md)
- [Logs en temps réel](docs/architecture/components/logging/03-real-time-logs.md)
- [Artéfacts](docs/architecture/components/storage/04-artifacts.md)
- [Sécurité](docs/architecture/components/security/05-security.md)
- [Scheduling des ressources](docs/architecture/components/scheduler/06-resource-scheduling.md)
- [Git et webhooks](docs/architecture/components/api/07-git-webhooks.md)
- [Versionnement des pipelines](docs/architecture/components/pipeline/08-pipeline-versioning.md)
- [Worker](docs/architecture/components/worker/09-worker-architecture.md)
- [Modèle de données — référence](docs/architecture/data-model/10-data-model-reference.md)
- [Scheduler](docs/architecture/components/scheduler/11-scheduler-architecture.md)
- [MCD V0 (Mermaid)](docs/architecture/data-model/MCD_Rustkins_V0.mmd) · [Image](docs/architecture/data-model/MCD_Rustkins_V0.png)
- [MCD V1 (Mermaid)](docs/architecture/data-model/MCD_Rustkins_V1.mmd) · [Image](docs/architecture/data-model/MCD_Rustkins_V1.png)

## Domaines transversaux (entreprise et projet)

- [Dossier entrepreneurial — plan du livrable](docs/cross-cutting/entrepreneurial-report/README.md)
- [Présentation de Rustkins](docs/cross-cutting/company/project-presentation.md)
- [Structure de l'entreprise Rustkins](docs/cross-cutting/company/company-structure.md)
- [Business Model Canvas](docs/cross-cutting/business-model/business-model-canvas.md)
- [Business plan Rustkins 2027–2030](docs/cross-cutting/business-model/business-plan.md)
- [Index des domaines transversaux](docs/cross-cutting/README.md)
- [RGPD et protection des données](docs/cross-cutting/gdpr/README.md)
- [Compte rendu RGPD — 9 novembre 2026](docs/cross-cutting/gdpr/meeting-notes/2026-11-09-rgpd-meeting.md)
- [Compréhension des attentes RGPD — Rustkins](docs/cross-cutting/gdpr/comprehension-attentes-rgpd.md)
- [Modèle économique de Rustkins](docs/cross-cutting/business-model/business-model.md)
- [Direction artistique](docs/cross-cutting/art-direction/README.md)
- [Veille](docs/cross-cutting/technology-watch/README.md)
- [Veille concurrentielle CI/CD](docs/cross-cutting/technology-watch/competitive-landscape.md)
- [Veille technologique sur la stack](docs/cross-cutting/technology-watch/tech-stack-watch.md)
- [Éco-conception](docs/cross-cutting/eco-design/README.md)
- [Communication](docs/cross-cutting/communication/README.md)

## Base de connaissances et règles

- [Décisions d'architecture (ADR)](decisions/README.md)
- [Connaissances et dépannage](knowledge/README.md)
- [Procédures opérationnelles](docs/operations/README.md)
- [Recherche exploratoire et POC](research/README.md)
- [Gestion de projet Agile et Azure Boards](docs/project-management/README.md)
- [Workflow opérationnel RustkinsActivity et skills](docs/project-management/activity-journal-integration.md)
- [Organisation et contribution à la mémoire](docs/conventions/knowledge-management.md)

## Contribuer

- [Spécification de la validation documentaire et de la CI](docs/specifications/documentation-validation-ci.md)
- [Utilisation locale du validateur](docs/conventions/knowledge-management.md#8-validation-locale-et-ci)

- [Template ADR](templates/adr.md) · [Schéma ADR](schemas/adr.schema.json)
- [Template connaissance](templates/knowledge.md) · [Schéma connaissance](schemas/knowledge.schema.json)
- [Template runbook](templates/runbook.md) · [Schéma runbook](schemas/runbook.schema.json)
- [Template de document](templates/document.md) · [Schéma documentaire](schemas/document.schema.json)

Les répertoires thématiques de connaissances et d'opérations sont créés **à la demande**, sans documents fictifs.
