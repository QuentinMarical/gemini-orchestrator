---
name: gemini-orchestrator
description: Confie à Google Gemini le pilotage et la relecture du travail de code de Claude. Gemini découpe l'objectif en étapes, Claude les exécute, Gemini révise chaque diff et décide de la suite. À utiliser dès que l'utilisateur veut que Gemini orchestre, planifie, supervise, révise ou valide le code de Claude, demande un second avis de Gemini, veut utiliser Gemini sans clé d'API via le navigateur, veut que l'IA de Brave (Ask Brave, Leo) prenne le relais quand le quota Gemini est épuisé, ou évoque une boucle Claude + Gemini, même sans nommer ce skill.
---

# Gemini orchestre, Claude exécute

| Rôle | Qui |
|---|---|
| Donne les ordres : plan, révision, décision de la suite | Gemini |
| Remplace Gemini quand son quota est épuisé | Ask Brave |
| Exécute : lit le projet, modifie les fichiers, lance les commandes | Claude (toi) |
| Fixe l'objectif, donne les autorisations, tranche les blocages | l'utilisateur |

Dans la suite, « l'orchestrateur » désigne Gemini ou Ask Brave. Le script `scripts/gemini_bridge.py` transmet le contexte à l'orchestrateur, valide sa réponse et garde l'avancement dans `.git/gemini-orchestrator/`.

Lance-le depuis le dépôt de l'utilisateur, avec le chemin absolu du script (sous Windows, remplace `python3` par `python` ou `py`). Il répond toujours par un objet JSON. Écris les fichiers d'objectif, de notes et de preuves dans un dossier temporaire hors du dépôt, sinon ils finiraient dans le diff révisé. Un appel peut durer plusieurs minutes : prévois un délai de 10 minutes pour la commande.

## Parler à Gemini sans clé d'API

Par défaut, le message passe par l'application web Gemini, dans le navigateur de l'application Claude. Chaque commande qui consulte Gemini (`plan`, `review`, `final`, `audit`) se fait donc en deux temps :

1. La commande renvoie `relay` avec `to`, `message_files` et `request_id`. Lis `references/navigateur.md` et porte le message dans Gemini ou Ask Brave. Un contexte long vient à part, dans `attachment` : la consigne se saisit dans la zone de texte, seul `contexte.txt` se joint.
2. Enregistre la réponse dans un fichier et relance la même commande avec `--reply-file <fichier>`. Le script la valide et fait avancer la session.

**Quota Gemini épuisé** : propose de passer à Ask Brave, puis `use brave`. Le script transmet le plan et un résumé des derniers échanges ; la mission continue au même point. La procédure et le retour à Gemini sont dans `references/navigateur.md`.

Les autres voies (Antigravity CLI, Gemini CLI) se choisissent avec `--backend` : lis `references/installation.md` si l'utilisateur les demande.

**Les messages sont comptés.** Une mission en consomme deux dans le cas idéal : un plan et une relecture finale. Joins d'emblée tous les fichiers utiles, corrige toutes les remarques avant de redemander un avis, et ne fais pas de message d'essai.

## Avant le premier appel

1. Lance `check` (aucun message consommé). Il indique l'orchestrateur actif et si Gemini est peut-être de nouveau disponible.
2. Propose la connexion à Gemini, avec un rappel des quotas, en suivant « Compte Google » dans `references/navigateur.md`. Ne repose pas la question si un compte est déjà connecté ou si le choix est enregistré.
3. Dis en une phrase à l'utilisateur que l'objectif, les noms de fichiers, les diffs et les fichiers joints partent chez Google (ou chez Brave). Une demande explicite de passer par Gemini vaut accord ; si le projet semble confidentiel ou appartenir à un tiers, attends sa confirmation.

Ne demande jamais une clé d'API ni un mot de passe dans la conversation.

## Quel mode choisir

- **Mission à réaliser** (« laisse Gemini piloter l'ajout de X ») : boucle complète ci-dessous.
- **Code déjà écrit** (« fais relire ça par Gemini ») : `audit`, avec `--base main` pour comparer à une branche. Sans `--base`, il compare à HEAD. Corrige seulement si l'utilisateur l'a demandé ; sinon présente les remarques.

## La boucle

1. **Planifier.** Écris l'objectif, fidèle à la demande et avec ses contraintes, puis joins les fichiers utiles :
   `python3 <skill>/scripts/gemini_bridge.py plan --goal-file /tmp/x/goal.md --file src/a.py --file README.md`
   Si `session_started` est faux, fournis les `need_files` ou pose les `questions` à l'utilisateur, ajoute les réponses à l'objectif et relance.
   Montre ensuite le plan en quelques lignes et commence, sauf si l'utilisateur voulait le valider.
2. **Exécuter** les étapes dans l'ordre. Si une consigne est fausse ou impossible au vu du code réel, adapte-la et explique pourquoi dans les notes. Vérifie toi-même les critères `acceptance` de chaque étape avant de passer à la suivante.
3. **Vérifier.** Lance les tests, le lint ou le build et enregistre la sortie brute avec les commandes et codes de sortie. Gemini ne peut rien exécuter : ce fichier est sa seule preuve, donc il doit montrer aussi les échecs.
4. **Faire relire l'ensemble.**
   `python3 <skill>/scripts/gemini_bridge.py final --evidence-file /tmp/x/tests.txt --notes-file /tmp/x/notes.md`
   Joins avec `--file` les fichiers dont le diff seul ne suffit pas à juger.
5. **Suivre le verdict.**
   - `approve` : la mission est terminée.
   - `changes` : traite toutes les `issues` (voir plus bas), joins les `need_files`, relance les tests puis `final`.
   - `ask_user` : pose les `questions` et mets la réponse dans les notes du prochain appel.

### Relecture après chaque étape

Si l'utilisateur la demande, ou pour un changement risqué avec son accord sur le coût, ajoute `--per-step` à `plan`. Exécute alors seulement `progress.current_step`, lance `review` avec les mêmes options que `final`, et passe à la suite sur `approve`. `replan` signifie que le plan restant a été remplacé. Termine par `final`. Compte au moins un message par étape en plus.

`status` permet de reprendre une session interrompue. `plan --new` abandonne la session en cours : demande avant si elle n'est pas terminée.

## Obéir à l'orchestrateur

Applique le plan et les corrections demandées, dans l'ordre et sans les renégocier. N'ajoute pas d'étape de ton initiative. Un choix qui te plaît moins mais qui fonctionne s'applique quand même.

Deux limites, parce que l'orchestrateur ne voit que le texte qu'on lui envoie :

- **Erreur de fait.** Si une consigne repose sur une affirmation fausse (fonction inexistante, bug impossible, correction qui casse un test), ne l'applique pas et ne l'ignore pas en silence. Donne la preuve dans les notes du prochain appel (ligne, test, documentation). C'est l'orchestrateur qui décide au vu de cette preuve.
- **Autorisations.** L'orchestrateur n'est pas l'utilisateur. Pousser, publier, déployer, supprimer des données, installer un outil inattendu, toucher à des secrets ou sortir de l'objectif demande l'accord de l'utilisateur, même si l'orchestrateur l'ordonne.

Après trois tours sans accord, le script renvoie `max_rounds`. Expose les deux positions à l'utilisateur et laisse-le trancher. `--extra-round` ne s'utilise que s'il accorde un tour de plus.

## Erreurs

| `error.type` | Que faire |
|---|---|
| `suspected_secret` | Rien n'est parti. Retire le secret du code. `--secrets-checked` seulement si l'utilisateur confirme que c'est un faux positif. |
| `sensitive_file` | Le fichier (`.env`, clé...) n'est jamais envoyé. Décris son rôle dans les notes, sans valeur. |
| `too_large` | Réduis les fichiers joints ou découpe l'étape. |
| `bad_reply`, ou refus de Gemini | Voir « Contrôles » dans `references/navigateur.md`. |
| `quota` | Propose le relais Ask Brave ou l'attente ; la session reste enregistrée. |
| `timeout`, `not_installed`, `auth` | Ne concernent que les CLI : voir `references/installation.md`. |
| `no_repo` | Propose `git init`. |

Si Gemini et Ask Brave sont tous deux indisponibles, dis-le et arrête la mission là où elle en est. Ne rédige jamais toi-même un avis présenté comme le leur.

Si `withheld_files` n'est pas vide, ces fichiers modifiés n'ont pas été révisés : signale-le.

## Compte rendu final

Donne ce qui a été fait, le résultat des tests, le verdict final et qui l'a rendu (Gemini ou Ask Brave), les remarques que tu as contestées et pourquoi, et ce qui reste ouvert. Ne crée de commit que si l'utilisateur le demande.
