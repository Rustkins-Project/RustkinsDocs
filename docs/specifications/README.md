# Spécifications

Décrivent **le comportement attendu** : règles fonctionnelles, contrats, formats et validations. Ne pas y stocker des arbitrages historiques ou un journal d'erreurs.

## Formats de pipeline

- [Validation documentaire et CI](documentation-validation-ci.md)

- [YAML v0 (périmètre Rustkins V0)](pipeline/yaml-v0.md)
- [YAML v1 (périmètre Rustkins V1)](pipeline/yaml-v1.md)
- [YAML v2 (périmètre Rustkins V2)](pipeline/yaml-v2.md)

Les contrats YAML sont numérotés à partir de `0`, en accord avec la version du produit qui les introduit. Un produit peut accepter plusieurs versions du contrat : Rustkins V0 accepte v0, V1 accepte v0 et v1, V2 accepte v0, v1 et v2. Une nouvelle version du produit n'impose pas de nouveau contrat si le format reste inchangé.

Les spécifications API et fonctionnelles seront ajoutées dans ce dossier quand des contrats autonomes seront rédigés. Un contenu transversal ne doit pas être dupliqué dans chaque version : déclarer son périmètre de compatibilité.
