# Journal des versions

Toutes les évolutions notables de Space Ore sont consignées ici. Le format suit [Keep a Changelog](https://keepachangelog.com/fr/1.1.0/) et les numéros suivent le [versionnage sémantique](https://semver.org/lang/fr/).

## [Non publié]

## [1.0.2] — 2026-12-25

Un correctif de dépendances : rien ne change dans ce que fait le projet.

### Corrigé

- **Vite 6.4.6**, dans sa branche : la faille critique GHSA-p4f5-76q4-ffq7. Elle permettait d'exécuter du code sur le PC par le serveur de développement, quand on l'ouvre au réseau (`--host`). `package.json` relève son minimum.

## [1.0.1] — 2026-10-31

Vite passe en version 6 : ses alertes, sur le serveur de développement, ne se corrigeaient plus en Vite 4. Le site publié ne change pas.

### Modifié

- Vite 4.5.14 → 6.4.5, avec rollup 4 et esbuild 0.25 : les alertes ouvertes de Dependabot sur Vite et esbuild sont soldées.

## [1.0.0] — 2026-10-31

La première version numérotée de Space Ore, en ligne sur https://space-ore.netlify.app.

### Ajouté

- Le site d'une entreprise fictive de minerais venus du cosmos, sur ordinateur et sur téléphone.
- Le fond étoilé, et des images dix fois plus légères.
- La tenue du dépôt : chaque modification sort désormais en version, avec son tag annoté, sa release GitHub et son entrée dans ce journal.

[Non publié]: https://github.com/MaximePortalier/Space-Ore/compare/v1.0.2...HEAD
[1.0.2]: https://github.com/MaximePortalier/Space-Ore/releases/tag/v1.0.2
[1.0.1]: https://github.com/MaximePortalier/Space-Ore/releases/tag/v1.0.1
[1.0.0]: https://github.com/MaximePortalier/Space-Ore/releases/tag/v1.0.0
