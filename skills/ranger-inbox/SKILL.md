---
name: ranger-inbox
description: Transformer la matière brute de inbox/ en notes reliées dans brain/. Déclencheurs : « range l'inbox », dépôt d'un texte, d'une note de réunion ou d'un extrait de doc.
version: 1
---

# Ranger l'inbox

## Étapes
1. Lister `inbox/`. Pour chaque élément, en commençant par le plus ancien :
2. **Filtrer** : secret (mot de passe, jeton, clé), donnée client ou donnée personnelle → ne rien recopier, signaler à l'utilisateur, supprimer l'élément.
3. **Extraire les notions** : système, équipe, personne (rôle seulement), process, décision, terme.
4. **Chercher avant de créer** : `brain/index.md`, `brain/glossaire.md`, puis recherche du nom et de ses synonymes dans `brain/`. Notion existante → compléter le fichier. Sinon → nouveau fichier `brain/<dossier>/<nom-en-kebab>.md` au format de `/AGENTS.md`.
5. **Fait ou hypothèse** : ce qui est affirmé par une source va dans « Ce qu'on sait » avec `(Source : …, AAAA-MM-JJ)`. Ce qui est déduit va dans « À vérifier ». Une source plus récente qui contredit → l'ancienne ligne passe en « Historique ».
6. **Relier** : `[[nom]]` vers chaque notion liée, dans les deux sens. Ajouter la notion à `brain/index.md`.
7. **Glossaire** : chaque acronyme ou mot maison → `brain/glossaire.md`.
8. **Questions** : chaque trou repéré → `brain/questions.md` (question, date, à qui demander).
9. Supprimer l'élément de `inbox/`.

## Sortie
Trois lignes : notions créées, notions complétées, questions ouvertes ajoutées.
