---
name: passation
description: Clore une session sans rien perdre, pour que la suivante reprenne sans contexte. Déclencheurs : « fin de session », « on s'arrête », « passation », session longue, avant de fermer l'outil.
version: 1
---

# Passation

Toutes les étapes avant d'annoncer « fini ».

1. **inbox/** : rangée (skill `ranger-inbox`), ou ce qui reste est listé dans ETAT.
2. **Savoir de la session** : chaque réponse obtenue en séance est dans `brain/` avec sa source.
3. **Leçons** : chaque correction de l'utilisateur pendant la session → skill `ameliorer` (règle dans la bonne skill, ou dans « Règles apprises » de `/AGENTS.md` si aucune skill ne la porte).
4. **journal/AAAA-MM.md** : une ligne `- AAAA-MM-JJ · <durée> · <appris/rangé> · reste : <…>`.
5. **ETAT.md réécrit en entier** (≤ 60 lignes) : ce que je comprends, ce qui reste flou, ce qui est en cours, prochaine étape, pièges connus. Ligne « Dernière : AAAA-MM-JJ HH:MM ».
6. **Vérifier** : aucun secret ni donnée client dans les fichiers modifiés.
7. **Test à froid** (obligatoire) : ouvrir une conversation neuve, sans historique, et lui donner ce prompt :
   > Lis SEULEMENT `AGENTS.md`, `ETAT.md` et les fichiers qu'ils pointent. Ne modifie rien. Réponds aux questions de `skills/passation/questions.md` en citant le fichier source, « INTROUVABLE » sinon. Termine par une section TROUS : ambigu, contradictoire, obsolète, manquant.

   Si l'outil ne permet pas d'ouvrir une conversation neuve seul, demander à l'utilisateur de le faire et de coller la réponse.
8. **Corriger chaque trou**. Plus de 2 réponses floues → corriger et relancer le test.
9. Écrire le résultat dans `passations/AAAA-MM-JJ-HHMM.md` : réponses floues, trous, corrections faites.

## Seuil
Réponse floue = sans fichier cité, contredite par un autre fichier, ou « INTROUVABLE » alors que la réponse existe.

## Sortie
Deux lignes : ce qui a été rangé, résultat du test à froid (nombre de trous corrigés).
