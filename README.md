# RustkinsDocs

La documentation du produit est regroupée dans `docs/` (architecture, conventions, opérations, gestion de projet, spécifications, versions et domaines transversaux). L'index, les décisions, les connaissances, les recherches, les modèles et les schémas restent à la racine du dépôt.

Référentiel documentaire et mémoire collective de **Rustkins** : spécifications, architecture, décisions, connaissances réutilisables, procédures et conventions. Les documents Markdown restent la source de vérité : l'index facilite leur découverte mais ne remplace pas leur contenu.

**[Accéder à l'index de la documentation](INDEX.md)** · **[Règles de contribution, validation locale et gouvernance](docs/conventions/knowledge-management.md)**

## Où ranger une information ?

| Nature de l'information | Dossier | Exemple |
| --- | --- | --- |
| Objectifs et périmètre d'une version | [versions/](docs/versions/README.md) | V0, V1, roadmap |
| Comportement attendu du produit | [specifications/](docs/specifications/README.md) | Syntaxe YAML, règles API |
| Organisation technique des composants | [architecture/](docs/architecture/README.md) | Scheduler, RabbitMQ, modèle de données |
| Arbitrage technique ou architectural | [decisions/](decisions/README.md) | ADR acceptée ou proposée |
| Observation durable et réutilisable | [knowledge/](knowledge/README.md) | Débogage, pièges, patterns |
| Procédure reproductible | [operations/](docs/operations/README.md) | Déploiement, maintenance, incident |
| Gestion Agile, sprints, DoD | [project-management/](docs/project-management/README.md) | Processus Azure Boards et suivi de projet |
| Règle d'équipe ou de contribution | [conventions/](docs/conventions/knowledge-management.md) | Git, qualité, mémoire collective |
| Enjeux transversaux (RGPD, économie, design, veille, éco-conception, communication) | [cross-cutting/](docs/cross-cutting/README.md) | Registre RGPD, modèle économique, documents de communication |
| Étude exploratoire sans décision | [research/](research/README.md) | Comparaison, POC |

**Autres sources de vérité :**
- Azure Boards : backlog, états, itérations et tâches.
- RustkinsActivity : journal des interventions (pas un duplicata de cette documentation).
- GitHub (repos du code) : implémentation, commits et PR.
- RustkinsDiscordBot : discussion et validation d'une réponse, avant éventuelle formalisation en ADR.

## Règles essentielles

1. Rechercher un document existant avant d'en créer un nouveau ; mettre à jour la source canonique.
2. Aligner la numérotation initiale de la **version du produit** (V0, V1, V2…) et du **contrat YAML** (v0, v1, v2…), tout en conservant des versions distinctes : le produit peut accepter des contrats antérieurs.
3. Préciser la version concernée lorsque le comportement diffère selon les versions.
4. Les connaissances sont publiables **sans revue obligatoire** ; une ADR exige **au moins une approbation d'un autre membre** avant fusion.
5. Les propositions et recherches ne sont pas des décisions officielles.
6. Ne jamais publier de secret, jeton ou transcription privée dans le dépôt.

Les documents historiques sont classés par nature. Utiliser [l'index](INDEX.md) pour retrouver les spécifications et références techniques.

Les documents Markdown de référence sous `docs/` (hors fichiers `README.md`) possèdent des **métadonnées YAML visibles sur GitHub** (identifiant, statut, version du produit, sujets, résumé). Les documents classiques utilisent [le schéma documentaire](schemas/document.schema.json) et [le template](templates/document.md) ; les runbooks utilisent [leur schéma](schemas/runbook.schema.json) et [leur template](templates/runbook.md). Les `README.md` sont réservés à la navigation et ne portent aucune métadonnée. Les ADR et connaissances conservent leurs schémas dédiés. La [convention de documentation](docs/conventions/knowledge-management.md#8-validation-locale-et-ci) décrit les commandes de validation.
