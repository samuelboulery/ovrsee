<div align="center">
  <img src="./build/icon.svg" alt="" width="88" height="88">

  # Ovrsee

  **Une app de bureau pour reprendre un projet Claude Code là où on l'a laissé.**

  [English](./README.md) · Français
</div>

![Onglet Aperçu : compteurs du projet, santé du dépôt, branches et terminal intégré](./docs/screenshots/apercu.webp)

> **Statut : expérimentation terminée.** J'ai construit Ovrsee entre août et octobre 2026
> et je l'ai utilisé sur mes propres projets. Je ne m'en sers plus au quotidien, il n'est
> donc plus maintenu. Le code reste ici comme trace de l'idée.

## Le problème

Quand on construit avec un agent IA, le raisonnement vit dans une conversation qui
disparaît. Trois semaines plus tard, rien ne dit comment l'app fonctionne, ce qu'il
restait à faire, ni pourquoi un choix a été fait.

Ovrsee enregistre ce contexte pendant le travail, puis le montre au même endroit.

## Le principe

1. **On approuve un plan dans Claude Code.** Un hook l'enregistre en markdown.
2. **On commite.** Un hook git relie le commit à son plan, puis un robot ouvre l'app et
   prend une capture datée de chaque page.
3. **On revient plus tard.** L'app montre les pages, l'historique et les tickets ouverts.
   Claude Code lit les mêmes données par un serveur MCP.

Tout est stocké dans le dépôt observé, sous `ovrsee/`, en markdown, JSON et images.
L'app n'est qu'une vue : si on la supprime, rien n'est perdu.

## En images

| | |
|---|---|
| ![Onglet Produit](./docs/screenshots/produit.webp) **Produit.** La carte des pages de l'app, avec leurs captures dans le temps. | ![Onglet Historique](./docs/screenshots/historique.webp) **Historique.** Chaque plan, avec ses commits et ses tickets. |
| ![Onglet Tableau](./docs/screenshots/tableau.webp) **Tableau.** Un fichier markdown par ticket, lisible aussi par l'agent. | ![Onglet Navigateur](./docs/screenshots/navigateur.webp) **Navigateur.** On désigne un élément de l'app et on envoie un commentaire à Claude. |
| ![Onglet Données](./docs/screenshots/donnees.webp) **Données.** Les tables et leurs usages, lus depuis Graphify. | ![Onglet Stack](./docs/screenshots/stack.webp) **Stack.** Chaque dépendance, et pourquoi elle est là. |

## Les partis pris

- **Lire d'abord.** Ovrsee n'exécute pas de lui-même le code du projet observé. Lancer son
  serveur de dev demande un accord explicite, gardé hors du dépôt.
- **Des fichiers, pas une base de données.** Les données restent lisibles et versionnées
  sans l'app.
- **Des captures datées, pas une documentation vivante.** Une vieille image datée est
  honnête. Une description périmée ne l'est pas.
- **Peu de dépendances.** Cinq en production, et des tests sur le lanceur intégré de Node.

Le document de cadrage d'origine détaille les alternatives écartées :
[`docs/cadrage.md`](./docs/cadrage.md).

## Technique

Electron, React, TypeScript et Vite pour l'app. Node sans framework pour les hooks, le
crawl (Playwright) et le serveur MCP. xterm.js et node-pty pour le terminal.

| Dossier | Rôle |
|---|---|
| `app/` | Interface React |
| `electron/` | Processus principal, barre de menus, terminal |
| `server/` | Routes de données partagées par le navigateur, Electron et le serveur MCP |
| `hooks/` | Capture des plans, rattachement des commits, tickets, ligne de commande |
| `crawl/` | Découverte des pages et captures |
| `mcp/` | Serveur MCP pour Claude Code |
| `skills/` | Les deux skills Claude Code que l'app peut installer |
| `site/` | Page de présentation, [ovrsee.app](https://ovrsee.app/) |

## Lancer l'app

Il faut Node 22 ou plus, pnpm, et Google Chrome pour le crawl. Développé sur macOS.

```bash
pnpm install
pnpm electron
```

L'app s'ouvre vide et demande de choisir un dépôt. L'équiper y ajoute un dossier `ovrsee/`
et des hooks git, et inscrit des hooks dans `~/.claude/settings.json`.

```bash
pnpm test
```

## Licence

[MIT](./LICENSE)
