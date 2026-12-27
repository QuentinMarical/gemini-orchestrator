# gemini-orchestrator

Skill Claude Code qui confie à Google Gemini le pilotage et la relecture du travail de code de Claude.

**Sans clé d'API.** Claude ouvre l'application web Gemini dans le navigateur de l'application Claude, y porte le message et rapporte la réponse.

Gemini découpe l'objectif en étapes, Claude les exécute et lance les tests, puis Gemini relit l'ensemble : il approuve, demande des corrections ou pose une question. Une mission consomme deux messages Gemini dans le cas idéal. Une relecture après chaque étape est possible sur demande.

## Installation

```bash
npx skills add QuentinMarical/gemini-orchestrator
```

Ou à la main : copiez `skills/gemini-orchestrator/` dans `~/.claude/skills/` (sous Windows, `$env:USERPROFILE\.claude\skills\`), puis redémarrez Claude Code.

Prérequis : `git`, Python 3.9+ (sans dépendance) et un navigateur que Claude peut piloter (celui de l'application Claude, ou Claude in Chrome). Connectez-vous à Gemini dans ce navigateur pour profiter de votre abonnement.

Deux autres voies existent avec `--backend` : Antigravity CLI (`agy`, compte Google, sans clé, quota réduit hors Ultra) et Gemini CLI (`gemini`, clé payante ou licence entreprise). Détails dans [`installation.md`](skills/gemini-orchestrator/references/installation.md).

## Utilisation

Dans un dépôt git, demandez par exemple :

- « Laisse Gemini piloter l'ajout de l'export CSV. »
- « Fais relire mes modifications par Gemini. »

## Garde-fous

- **Gemini n'exécute rien.** Il reçoit du texte et renvoie un avis ; seul Claude agit sur le projet.
- **Pas d'approbation à l'aveugle.** Chaque message porte une empreinte : si le code change avant la réponse, elle est refusée.
- **Claude vérifie chaque remarque** et peut la contester, preuve à l'appui. Après trois tours sans accord, l'utilisateur tranche.
- **Fichiers sensibles exclus.** `.env`, clés et fichiers d'identifiants ne sont jamais envoyés, et un motif de secret connu bloque l'envoi.
- **Dépôt préservé.** Les diffs passent par un index temporaire : ni votre index ni votre historique ne changent.

## Limites

- L'objectif, les noms de fichiers, les diffs, les sorties de tests et les fichiers joints sont envoyés à Google. La détection des secrets repose sur des motifs : un secret d'un autre format passerait.
- Selon les réglages de votre compte, Google peut conserver les conversations Gemini et s'en servir. Ses conditions encadrent aussi l'accès automatisé à ses services : le skill envoie un message à la fois, à votre demande.
- La voie web dépend de l'interface de gemini.google.com, qui peut changer.
- Voie web testée de bout en bout sur un petit exemple avec le navigateur intégré, sans connexion. Le collage par presse-papiers, prévu pour les longs messages, n'a pas été testé. Gemini CLI 0.74.1 a été testé face à un serveur simulé ; pour Antigravity CLI 1.6.4, seules les options et la réponse d'un compte non connecté l'ont été.

## Licence

[MIT](LICENSE)
