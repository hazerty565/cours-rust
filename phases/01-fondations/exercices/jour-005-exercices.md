# Jour 005 — Énoncés des exercices

Environnement : [Rust Playground](https://play.rust-lang.org/)

## Exercice 1 — Compteur de 1 à 10 (simple)
Utiliser une boucle \`for\` pour afficher les nombres de 1 à 10 inclus.

**Réussite :** 10 apparaît bien et chaque nombre est affiché une fois. Expliquer la différence entre \`1..10\` et \`1..=10\`.

## Exercice 2 — Surveillance de température (moyen)
Initialiser une température à 60 °C. Tant qu'elle est inférieure à 80 °C, l'augmenter de 5 °C et afficher la mesure. Lorsque la boucle se termine, afficher \`ALERTE : température maximale atteinte\`.

**Réussite :** la boucle s'arrête et le message final apparaît après la boucle.

## Exercice 3 — Contrôle de production (difficile)
Utiliser une boucle \`loop\` pour examiner les pièces numérotées. La pièce 4 est défectueuse : l'annoncer comme rejetée et ne pas afficher son traitement. À la pièce 8, déclencher un arrêt d'urgence et quitter la boucle avant le traitement de cette pièce.

Utiliser \`continue\` pour ignorer le reste du passage de la pièce 4 et \`break\` pour quitter à la pièce 8.

**Réussite :** aucune pièce rejetée ou arrêtée n'est annoncée comme traitée ; expliquer précisément l'ordre d'exécution.
