---
name: audit-hebdo
description: Contrôler une fois par semaine la santé du cerveau et la direction prise. Déclencheurs : « audit du cerveau », « audit de la semaine », premier lancement de la semaine si le dernier audit a plus de 7 jours.
version: 1
---

# Audit hebdo

Lecture seule, sauf le rapport, ETAT.md et une ligne de journal.
Au début de chaque session, si le dernier fichier `passations/*-audit.md` a plus de 7 jours : proposer cet audit.

## Lire
`/AGENTS.md` (Mission), `journal/` des 7 derniers jours, `ETAT.md`, les passations de la semaine, `brain/`.

## Vérifier (chaque point prouvé par un fichier)
1. **Orphelines** : notes de `brain/` sans aucun lien entrant ni présence dans `index.md`.
2. **Doublons** : deux notes pour la même notion (nom, acronyme, synonyme).
3. **Contradictions** : deux faits incompatibles sans « Historique ».
4. **Hypothèses moisies** : lignes « À vérifier » de plus de 30 jours.
5. **Questions dormantes** : `brain/questions.md` sans réponse depuis plus de 14 jours.
6. **Sources manquantes** : faits sans `Source :`.
7. **Dérive** : travail de la semaine qui n'a rien ajouté à la compréhension de l'environnement.
8. **Règles** : règles de `AGENTS.md` ou des skills jamais utiles → proposer de les retirer.

## Noter /10
−1 par tranche de 5 orphelines, −1 par doublon ou contradiction laissé, −1 par tranche de 5 hypothèses moisies, −2 si le journal a un trou de session, −2 si la dernière passation n'a pas de test à froid.

## Écrire
`passations/AAAA-MM-JJ-audit.md` : note, 5 constats au plus, 3 corrections. Si note < 7 : ligne « ⚠️ Audit AAAA-MM-JJ : N/10 — lire passations/… avant tout » en tête de `ETAT.md`. Ligne dans le journal.

## Sortie
Trois lignes : note, constat principal, première correction.
