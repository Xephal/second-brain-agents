# second-brain-agents

Template de « second cerveau » en markdown, construit au fil de l'eau par un agent de code (IBM Bob, Claude Code, Codex… tout outil qui lit `AGENTS.md`) pour comprendre l'environnement dans lequel on travaille : systèmes, équipes, process, jargon, décisions.

**Ce repo public ne contient que la structure.** Le cerveau rempli vit dans un repo privé ou interne à l'entreprise — jamais ici.

## Démarrer
1. Copier ce repo dans un espace autorisé par l'entreprise (git interne, dossier local).
2. Ouvrir le dossier dans l'agent : il lit `AGENTS.md` à la racine, puis celui du dossier où il travaille.
3. Déposer tout ce qu'on découvre dans `inbox/` (copier-coller, notes de réunion, extrait de doc) et dire « range l'inbox ».
4. Poser des questions : l'agent répond depuis `brain/` et dit quand il ne sait pas.

## Structure
| Fichier / dossier | Rôle |
|---|---|
| `AGENTS.md` | Règles de l'agent : comment lire, ranger, s'améliorer |
| `ETAT.md` | Où on en est : ce que je comprends, ce qui reste flou (≤ 60 lignes) |
| `journal/` | Une ligne datée par session |
| `inbox/` | Matière brute pas encore rangée |
| `brain/` | Le savoir rangé, une notion par fichier, reliées par `[[liens]]` |
| `brain/index.md` | Carte d'entrée du cerveau |
| `brain/glossaire.md` | Acronymes et jargon |
| `brain/questions.md` | Ce qu'on ne sait pas encore, à qui demander |
| `skills/` | Procédures versionnées : ranger l'inbox, passation, audit hebdo, s'améliorer |
| `passations/` | Résultats des tests à froid et des audits |
