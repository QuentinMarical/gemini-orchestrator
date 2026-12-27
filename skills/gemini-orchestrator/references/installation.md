# Les voies possibles

Il faut `git` et Python 3.9+ dans tous les cas.

| Voie | Accès | Quota |
|---|---|---|
| `web` (défaut) | Application Gemini dans le navigateur, sans clé | celui de l'application Gemini |
| `--backend brave` | Ask Brave dans le navigateur, gratuit, sans compte ni clé | relais quand celui de Gemini est épuisé |
| `--backend agy` | Antigravity CLI, compte Google, sans clé | celui d'Antigravity, réduit hors abonnement Ultra |
| `--backend gemini` | Gemini CLI, clé d'API payante ou licence Code Assist entreprise | selon la clé ou la licence |

`use <voie>` mémorise le choix pour le dépôt ; `--backend` ne vaut que pour une commande. La variable `GEMINI_ORCHESTRATOR_BACKEND` change la voie par défaut de l'ordinateur. `--model` ne concerne que les deux CLI ; sur le web, l'utilisateur choisit le modèle dans l'application.

## Web

Rien à installer. Il faut un navigateur que Claude peut piloter : celui de l'application Claude, ou Claude in Chrome. Voir `navigateur.md`.

Selon les réglages d'activité du compte, Google peut conserver les conversations et s'en servir pour améliorer ses services. L'utilisateur vérifie ce réglage avant d'envoyer du code sensible. Les conditions de Google encadrent l'accès automatisé à ses services : garde un rythme normal, un message à la fois, à la demande de l'utilisateur.

## Antigravity CLI

Installation officielle : https://antigravity.google/docs/cli/ (version 1.6 ou plus récente, à cause de `--no-server`). L'utilisateur lance ensuite `agy login` une fois. Le script retire `GEMINI_API_KEY` et `GOOGLE_API_KEY` de l'environnement d'`agy`, pour ne jamais facturer une clé par surprise.

## Gemini CLI

`npm install -g @google/gemini-cli` (testé avec la 0.74.1). Depuis le 18 juin 2026, il ne sert plus les comptes Google personnels. La clé se place dans la variable `GEMINI_API_KEY`, définie par l'utilisateur hors de la conversation.

## Isolation des CLI

Elles tournent dans un dossier temporaire vide, tous leurs outils refusés. Ne remplace pas cela par le mode plan de Gemini CLI : hors terminal interactif, sa documentation indique qu'il passe automatiquement en exécution sans validation à la sortie du plan. Si l'organisation impose ses règles dans le dossier système de Gemini CLI, `--admin-policy` est ignoré ; restent le dossier vide et le refus par défaut des actions à confirmer.
