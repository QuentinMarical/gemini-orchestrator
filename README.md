# gemini-orchestrator

Skill Claude Code qui confie à Google Gemini le pilotage et la relecture du travail de code de Claude.

**Sans clé d'API.** Claude ouvre l'application web Gemini dans le navigateur de l'application Claude, y porte le message et rapporte la réponse.

Gemini découpe l'objectif en étapes, Claude les exécute et lance les tests, puis Gemini relit l'ensemble : il approuve, demande des corrections ou pose une question. Une mission consomme deux messages Gemini dans le cas idéal. Une relecture après chaque étape est possible sur demande.

| Rôle | Qui |
|---|---|
| Donne les ordres | Gemini |
| Remplace Gemini quand son quota est épuisé | Ask Brave (gratuit, sans compte) |
| Exécute | Claude |
| Fixe l'objectif, autorise, tranche | Vous |

## Installation

```bash
npx skills add QuentinMarical/gemini-orchestrator
```

Ou à la main : copiez `skills/gemini-orchestrator/` dans `~/.claude/skills/` (sous Windows, `$env:USERPROFILE\.claude\skills\`), puis redémarrez Claude Code.

Prérequis : `git`, Python 3.9+ (sans dépendance) et un navigateur que Claude peut piloter (celui de l'application Claude, ou Claude in Chrome). Au premier usage, Claude propose de vous connecter à votre compte Google, ou de continuer sans compte.

Deux autres voies existent avec `--backend` : Antigravity CLI (`agy`, compte Google, sans clé, quota réduit hors Ultra) et Gemini CLI (`gemini`, clé payante ou licence entreprise). Détails dans [`installation.md`](skills/gemini-orchestrator/references/installation.md).

## Quand le quota Gemini est épuisé

Claude propose de passer à [Ask Brave](https://search.brave.com/ask). Brave reçoit le plan de Gemini, l'avancement et un résumé des derniers échanges, puis continue au même point. Au retour de Gemini, le résumé fait le chemin inverse.

Ask Brave efface ses conversations après 24 heures d'inactivité. Chaque échange est donc archivé dans `.git/gemini-orchestrator/archive/`, sur votre ordinateur. Les longs messages sont découpés en parties de 30 000 caractères, taille réglable avec `--part-size`.

## Utilisation

Dans un dépôt git, demandez par exemple :

- « Laisse Gemini piloter l'ajout de l'export CSV. »
- « Fais relire mes modifications par Gemini. »

## Garde-fous

- **Gemini n'exécute rien.** Il reçoit du texte et renvoie un avis ; seul Claude agit sur le projet.
- **Pas d'approbation à l'aveugle.** Chaque message porte une empreinte : si le code change avant la réponse, elle est refusée.
- **Claude obéit à l'orchestrateur**, sauf erreur de fait, qu'il lui signale preuve à l'appui, et sauf action sensible (publier, supprimer, installer), qui demande votre accord. Après trois tours sans accord, l'utilisateur tranche.
- **Fichiers sensibles exclus.** `.env`, clés et fichiers d'identifiants ne sont jamais envoyés, et un motif de secret connu bloque l'envoi.
- **Dépôt préservé.** Les diffs passent par un index temporaire : ni votre index ni votre historique ne changent.

## Limites

- L'objectif, les noms de fichiers, les diffs, les sorties de tests et les fichiers joints sont envoyés à Google, ou à Brave pendant le relais. La détection des secrets repose sur des motifs : un secret d'un autre format passerait.
- Selon les réglages de votre compte, Google peut conserver les conversations Gemini et s'en servir. Ses conditions encadrent aussi l'accès automatisé à ses services : le skill envoie un message à la fois, à votre demande.
- Les voies web dépendent des pages de Gemini et de Brave, qui peuvent changer.
- Gemini et Ask Brave testés pour de vrai sur de petits exemples avec le navigateur intégré, sans compte. La connexion à un compte Google et une vraie panne de quota n'ont pas été testées. Le collage par presse-papiers, prévu pour les longs messages, n'a pas été testé. Gemini CLI 0.74.1 a été testé face à un serveur simulé ; pour Antigravity CLI 1.6.4, seules les options et la réponse d'un compte non connecté l'ont été.

## Licence

[MIT](LICENSE)
