---
name: ameliorer
description: Améliorer une skill ou une règle à partir d'un cas réel, et la versionner. Déclencheurs : l'utilisateur corrige l'agent, « améliore la skill », « tu t'es trompé », une skill a donné un mauvais résultat, étape « Leçons » de la passation.
version: 1
---

# Améliorer une skill

Une skill est un réglage qu'on ajuste : une petite correction à la fois, gardée seulement si l'usage la justifie.

## Entrée
- La skill visée (`skills/<nom>/SKILL.md`) ou, si aucune ne porte la règle, « Règles apprises » de `/AGENTS.md`.
- Le **cas réel** qui motive : une erreur, une règle manquante. Sans cas réel, pas de changement : noter l'idée dans « Hypothèses à tester » en fin de SKILL.md.

## Étapes
1. **Lire** SKILL.md et CHANGELOG.md en entier, « Rejetées » compris. Correction déjà rejetée et aucun fait nouveau → s'arrêter et le dire.
2. **Nommer la correction** en une phrase : quoi change, pourquoi, quel cas l'a montré.
3. **Corriger au plus petit** : réécrire la règle à sa place. Pas de date ni de version dans le corps. Une règle remplacée sort du corps.
4. **Rejouer** le cas motivant avec la nouvelle version (dans une conversation neuve si possible, qui ne lit que la SKILL.md). Pas mieux → remettre l'ancien texte, noter en « Rejetées ».
5. **Versionner** `version:` : +0.1 précision, +1 changement de méthode, inchangé pour la mise en forme.
6. **CHANGELOG.md** à côté de SKILL.md (le créer s'il manque) :
   ```
   - AAAA-MM-JJ · vN · quoi · pourquoi · cas qui l'a montré
   ## Rejetées
   - AAAA-MM-JJ · piste · pourquoi rejetée · fait qui la rouvrirait
   ```

## Règles
- SKILL.md ne dit que la version actuelle ; l'histoire est dans CHANGELOG.md.
- Soustraire avant d'ajouter : une règle qui ne sert plus se retire (ligne au CHANGELOG).
- Une règle répétée dans deux skills → la garder à un seul endroit, l'autre renvoie.
- Nouvelle skill : seulement quand une même procédure a servi deux fois. Même format (frontmatter name/description/version, CHANGELOG), et l'ajouter au tableau des déclencheurs de `/AGENTS.md`.

## Sortie
Trois lignes : correction gardée ou rejetée, cas rejoué, version et chemin du CHANGELOG.
