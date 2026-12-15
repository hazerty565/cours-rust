# Jour 007 — Énoncés des exercices

Environnement : [Rust Playground](https://play.rust-lang.org/)

**Statut :** énoncés préparés. Les tentatives et la correction seront consignées après réalisation.

## Exercice 1 — Composer un message (simple)
Déclarer un prénom comme \`&str\`. Créer une \`String\` contenant \`Bonjour \`, ajouter le prénom avec \`push_str\`, puis ajouter un point d'exclamation avec \`push\`. Afficher le résultat.

**Réussite :** afficher \`Bonjour Alex!\` (ou un autre prénom) et identifier quel élément est un \`&str\` et lequel est une \`String\`.

## Exercice 2 — Construire un message de supervision (moyen)
Créer une \`String\` vide avec \`String::new()\`. Ajouter successivement plusieurs informations textuelles : nom du système, état du moteur et état de l'alarme. Afficher le message final.

**Réussite :** utiliser \`push_str\` pour construire une chaîne modifiable et afficher un message complet.

## Exercice 3 — Parcourir un texte UTF-8 (difficile)
Créer une chaîne contenant un mot avec des caractères accentués, par exemple \`"été"\`. Afficher \`len()\`, puis parcourir ses caractères avec \`chars()\` et les afficher un par un. Expliquer pourquoi \`len()\` ne représente pas nécessairement le nombre de caractères visibles et pourquoi l'indexation \`texte[0]\` n'est pas permise.

**Réussite :** programme compilable, parcours correct et explication de la différence entre octets UTF-8 et caractères.
