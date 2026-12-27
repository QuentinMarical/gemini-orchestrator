# Installer et connecter Gemini

Il faut `git`, Python 3.9+ et l'une des deux CLI de Google. L'installation et la connexion sont faites par l'utilisateur, ou avec son accord.

| Accès de l'utilisateur | CLI |
|---|---|
| Clé d'API Gemini payante, licence Code Assist Standard ou Enterprise | Gemini CLI (`gemini`) |
| Compte Google personnel, gratuit, AI Pro ou Ultra | Antigravity CLI (`agy`) |

Depuis le 18 juin 2026, Gemini CLI ne sert plus les comptes Google personnels.

## Gemini CLI

`npm install -g @google/gemini-cli` (testé avec la version 0.74.1 ; le script utilise `--admin-policy` et `--skip-trust`).

La clé se place dans la variable `GEMINI_API_KEY`, définie par l'utilisateur dans son propre terminal ou son gestionnaire de secrets avant de lancer Claude. Elle ne passe jamais par la conversation.

## Antigravity CLI

Instructions officielles : https://antigravity.google/docs/cli/ . L'utilisateur lance ensuite `agy login` une fois ; les appels automatiques réutilisent cette connexion.

## Choix automatique

Avec une clé d'API, le script préfère `gemini` ; sinon `agy`. Pour forcer : `--backend gemini`, `--backend agy`, ou la variable `GEMINI_ORCHESTRATOR_BACKEND`. `--model` transmet un nom de modèle ; sans lui, la CLI prend son modèle par défaut.

## Où cela fonctionne

Là où Claude peut lancer des commandes, avec la CLI connectée et l'accès réseau à Google : en pratique Claude Code sur l'ordinateur de l'utilisateur. Dans un espace distant, la CLI, la connexion et l'accès réseau sont à prévoir à chaque nouvelle session.

## Isolation

Gemini tourne dans un dossier temporaire vide et tous ses outils sont refusés. Ne remplace pas cela par le mode plan de Gemini CLI : hors terminal interactif, sa documentation indique qu'il passe automatiquement en exécution sans validation à la sortie du plan. Si l'organisation impose ses propres règles dans le dossier système de Gemini CLI, `--admin-policy` est ignoré ; il reste alors le dossier vide et le refus par défaut des actions à confirmer.
