# Ovrsee

Expérimentation terminée, gardée comme démo : pas de nouvelle fonctionnalité, pas de
nouvelle dépendance. Présentation dans [`README.fr.md`](./README.fr.md), cadrage dans
[`docs/cadrage.md`](./docs/cadrage.md). Ici, seulement ce que le code ne dit pas.

## L'invariant

**L'ovrsee lit ; il n'exécute que le terminal qu'on lui demande.** Un dépôt observé est
une entrée non fiable.

- Toute commande git visant un dépôt observé passe par `hooks/git.js`
  (`hooks/garde-git.test.js` le vérifie) : un `.git/config` peut nommer un exécutable.
- La commande `dev` d'`ovrsee.config.json` vient du dépôt observé. Elle exige un accord,
  gardé dans `~/.claude/ovrsee/trust.json`, jamais dans le dépôt.
- Terminal, crawl et secrets passent par IPC Electron, jamais par `/api/*` : le dev server
  Vite sert aussi ces routes, en HTTP local non authentifié.
- Les secrets d'intégration vivent dans `~/.claude/ovrsee/integrations.json`.
- Ne pas poser `server.host` ni élargir `server.allowedHosts` dans `vite.config.js` : la
  protection contre le DNS rebinding en dépend.

## Architecture

`server/api.js` a trois hôtes (Vite, protocole `ovrsee://` d'Electron, `mcp/dispatch.js`)
et une seule implémentation, `resolve()`. Ne pas la dédoubler. Une route testée dans le
navigateur n'est pas testée dans Electron.

Seul `app/src` est typé. `ovrsee/` et `graphify-out/` sont des données locales, ignorées
par git.

## Commandes

- `pnpm electron` : l'app complète. `pnpm dev` : dans le navigateur, sans terminal.
- `pnpm test`, `pnpm typecheck`, `pnpm lint`. Tests en `node:test`, sans framework.
- `pnpm install:mac` : construit et installe l'app. `package:win` exige une machine Windows.

## Pièges

- `app/src/pty.ts` n'importe jamais xterm ; seul `useTerminal.ts` le fait, sinon le
  découpage du bundle saute en silence.
- Pas de script inline dans `app/index.html` : la CSP d'`ovrsee://` le refuse, le dev
  server non.
- Electron reçoit le réglage de thème (`light`, `dark`, `system`), pas le thème résolu :
  un `themeSource` forcé fige `prefers-color-scheme`.
- Le stdout du serveur MCP est le transport : les traces vont sur stderr.
- Une dépendance utile à l'app livrée va dans `dependencies` : electron-builder élague le
  reste.
- `node-pty` est natif : déballé de l'asar, et `spawn-helper` doit rester exécutable.
- Les réglages pnpm vivent dans `pnpm-workspace.yaml`, pas dans `.npmrc`.
- `site/fr/` est engendré depuis `site/index.html` et `site/dict.json`.
- Les noms de jobs de `ci.yml` sont cités par le ruleset de `main` : ne pas les renommer.

## Conventions

- Code et identifiants en anglais, commentaires et commits en français.
- Styles via `s()` (`app/src/style.ts`) et les jetons d'`_ds/ovrsee/styles.css`.
- Fichiers sous 800 lignes, sauf `hooks/i18n.js` et `app/src/App.tsx`.
