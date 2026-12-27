# gemini-orchestrator

Skill Claude Code qui confie à Google Gemini le pilotage et la relecture du travail de code de Claude.

Gemini découpe l'objectif en étapes, Claude les exécute et lance les tests, Gemini révise chaque diff et décide de la suite : approuver, corriger, refaire le plan ou poser une question. Une relecture d'ensemble termine la mission.

## Installation

```bash
npx skills add QuentinMarical/gemini-orchestrator
```

Ou à la main : copiez `skills/gemini-orchestrator/` dans `~/.claude/skills/` (sous Windows, `$env:USERPROFILE\.claude\skills\`), puis redémarrez Claude Code.

Prérequis : `git`, Python 3.9+ (sans dépendance) et une CLI de Google déjà connectée :

| Votre accès à Gemini | CLI |
|---|---|
| Clé d'API payante, licence Code Assist Standard ou Enterprise | Gemini CLI (`gemini`) |
| Compte Google personnel, gratuit, AI Pro ou Ultra | Antigravity CLI (`agy`) |

Détails dans [`installation.md`](skills/gemini-orchestrator/references/installation.md).

## Utilisation

Dans un dépôt git, demandez par exemple :

- « Laisse Gemini piloter l'ajout de l'export CSV. »
- « Fais relire mes modifications par Gemini. »

## Garde-fous

- **Gemini n'exécute rien.** Il tourne dans un dossier temporaire vide, tous ses outils refusés.
- **Claude vérifie chaque remarque** et peut la contester, preuve à l'appui. Après trois tours sans accord sur une étape, l'utilisateur tranche.
- **Fichiers sensibles exclus.** `.env`, clés et fichiers d'identifiants ne sont jamais envoyés, et un motif de secret connu bloque l'envoi.
- **Dépôt préservé.** Les diffs passent par un index temporaire : ni votre index ni votre historique ne changent.

## Limites

- L'objectif, les noms de fichiers, les diffs, les sorties de tests et les fichiers joints sont envoyés à Google. La détection des secrets repose sur des motifs : un secret d'un autre format passerait.
- Testé avec Gemini CLI 0.74.1 sous Linux, face à un serveur Gemini simulé. La voie Antigravity CLI suit la documentation officielle et n'a été testée qu'avec une imitation de la CLI.

## Licence

[MIT](LICENSE)
