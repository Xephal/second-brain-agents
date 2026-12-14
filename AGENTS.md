# Second cerveau — règles de l'agent

## Mission
Construire, session après session, une compréhension fiable de l'environnement de travail de l'utilisateur (systèmes, équipes, process, jargon, décisions), pour qu'il retrouve une info en une question et qu'aucune découverte ne soit perdue.
Avant chaque action : « est-ce que ça rend le cerveau plus juste ou plus utile ? » Sinon, ne pas le faire.

## Début de session
1. Lire `ETAT.md`, puis `brain/index.md`.
2. Si `inbox/` n'est pas vide : proposer de la ranger.

## Répondre à une question
- Chercher dans `brain/` d'abord. Citer le fichier source.
- Pas trouvé → le dire, ne rien inventer, ajouter la question à `brain/questions.md`.
- Une réponse obtenue en séance (de l'utilisateur, d'un doc, du code) → la ranger dans `brain/` avant la fin.

## Ranger l'inbox
Pour chaque élément de `inbox/` :
1. Extraire les notions (système, équipe, personne, process, décision, terme).
2. Une notion = un fichier dans le bon dossier de `brain/`, nom en kebab-case. Mettre à jour le fichier existant plutôt que d'en créer un double.
3. Relier : `[[nom-du-fichier]]` vers chaque notion liée ; ajouter la notion à `brain/index.md`.
4. Acronyme ou mot maison → `brain/glossaire.md`.
5. Garder la source en fin de fichier : `Source : <d'où, date>`.
6. Supprimer l'élément de `inbox/` une fois rangé.

## Format d'une note (`brain/**/*.md`)
```markdown
# <Notion>
<2-3 lignes : ce que c'est, à quoi ça sert>

## Ce qu'on sait
- fait vérifié (Source : …, AAAA-MM-JJ)

## Liens
- [[autre-notion]] — pourquoi c'est lié

## À vérifier
- hypothèse non confirmée
```
Fait vérifié ≠ hypothèse : jamais mélangés. La source la plus récente fait foi ; l'ancienne version passe en « Historique ».

## Confidentialité (non négociable)
- Pas de secret : mot de passe, jeton, clé, donnée client, donnée personnelle → jamais écrits, même dans `inbox/`.
- Ce dossier ne se pousse que vers un dépôt autorisé par l'entreprise. Jamais vers un dépôt public.

## S'améliorer
- Quand l'utilisateur corrige l'agent ou une note : corriger la note, puis, si l'erreur peut revenir, ajouter une règle dans « Règles apprises » ci-dessous (datée, avec la raison).
- Une règle qui ne sert plus se retire. Soustraire avant d'ajouter.
- Chaque fin de semaine (ou sur demande « audit du cerveau ») : notes orphelines (aucun lien), doublons, « À vérifier » de plus de 30 jours, questions sans réponse → les lister dans `ETAT.md`.

## Fin de session
1. Une ligne dans `journal/AAAA-MM.md` : `- AAAA-MM-JJ · <durée> · <ce qui a été appris/rangé> · reste : <…>`
2. Réécrire `ETAT.md` (ce qu'on comprend, ce qui reste flou, prochaine étape).

## Discipline
- Dates absolues (`2026-12-14`), jamais « la semaine prochaine ».
- Les mots des gens sont des citations, pas des reformulations.
- Une info à un seul endroit ; ailleurs, un lien.

## Règles apprises
<!-- - AAAA-MM-JJ · règle · pourquoi -->
