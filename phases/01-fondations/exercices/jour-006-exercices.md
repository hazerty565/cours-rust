# Jour 006 — Énoncés des exercices

Environnement : [Rust Playground](https://play.rust-lang.org/)

## Exercice 1 — Températures (simple)
Créer un tableau de températures. Afficher la troisième mesure avec son indice, afficher le nombre de mesures avec \`len()\`, puis parcourir et afficher toutes les températures avec \`for\`.

**Réussite :** accès à l'indice 2, longueur correcte et parcours complet.

## Exercice 2 — Modifier un tableau (moyen)
Déclarer un tableau mutable de températures. Modifier les éléments aux indices 0 et 2, puis afficher toutes les valeurs.

**Réussite :** utiliser \`mut\`, l'indexation et une boucle \`for\`.

## Exercice 3 — Cartes détectées (difficile)
Créer un vecteur contenant les numéros de slots détectés \`[1, 2, 5]\`. Ajouter les slots 6 et 8 avec \`push()\`, afficher le nombre d'éléments avec \`len()\`, puis parcourir le vecteur.

**Réussite :** vecteur final \`[1, 2, 5, 6, 8]\`, longueur 5 et affichage de toutes les valeurs. Expliquer pourquoi l'indice dans le vecteur n'est pas forcément le numéro physique du slot.

### Expérimentations complémentaires (facultatives, réalisées pendant la séance)
Tester une boucle \`for\` qui ajoute plusieurs valeurs avec \`push()\`, puis comparer \`pop()\`, \`remove(index)\`, \`insert(index, value)\` et le remplacement \`vec[index] = value\`.
