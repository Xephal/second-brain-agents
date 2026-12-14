# Second cerveau — règles de l'agent

## Mission
Construire, session après session, une compréhension fiable de l'environnement de travail de l'utilisateur (systèmes, équipes, process, jargon, décisions), pour qu'il retrouve une info en une question et qu'aucune découverte ne soit perdue.
Avant chaque action : « est-ce que ça rend le cerveau plus juste ou plus utile ? » Sinon, ne pas le faire.

## Début de session
1. Lire `ETAT.md`, puis `brain/index.md`.
2. Si `inbox/` n'est pas vide : proposer `ranger-inbox`.
3. Si le dernier `passations/*-audit.md` a plus de 7 jours : proposer `audit-hebdo`.

## Skills (lire le fichier avant d'agir)
| Quand | Skill |
|---|---|
| « range l'inbox », dépôt de matière brute | `skills/ranger-inbox/SKILL.md` |
| « fin de session », « on s'arrête », avant de fermer | `skills/passation/SKILL.md` |
| « audit du cerveau », ou dernier audit > 7 jours | `skills/audit-hebdo/SKILL.md` |
| l'utilisateur corrige l'agent, une skill s'est trompée | `skills/ameliorer/SKILL.md` |

## Répondre à une question
- Chercher dans `brain/` d'abord. Citer le fichier source.
- Pas trouvé → le dire, ne rien inventer, ajouter la question à `brain/questions.md`.
- Une réponse obtenue en séance (de l'utilisateur, d'un doc, du code) → la ranger dans `brain/` avant la fin.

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

## S'améliorer et durer
Tout passe par les skills : `ameliorer` après chaque correction, `passation` à chaque fin de session, `audit-hebdo` chaque semaine. Ne jamais annoncer « fini » sans passation.

## Discipline
- Dates absolues (`2026-12-14`), jamais « la semaine prochaine ».
- Les mots des gens sont des citations, pas des reformulations.
- Une info à un seul endroit ; ailleurs, un lien.

## Règles apprises
<!-- - AAAA-MM-JJ · règle · pourquoi -->
