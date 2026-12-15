# Jour 004 — Énoncés des exercices

Environnement : [Rust Playground](https://play.rust-lang.org/)

## Exercice 1 — Seuil de température (simple)
Déclarer une température. Si elle dépasse 30 °C, afficher \`Surchauffe\`, sinon afficher \`Température normale\`.

**Réussite :** le programme choisit le bon message selon la valeur.

## Exercice 2 — Diagnostic de supervision (moyen)
Déclarer \`temperature\`, \`pression\` et \`alimentation_ok\`. Afficher :
- \`ALERTE\` si la température dépasse 90 OU si la pression dépasse 8 ;
- \`DÉFAUT ALIMENTATION\` si l'alimentation n'est pas correcte ;
- \`NORMAL\` dans les autres cas.

Choisir une structure conditionnelle qui respecte les priorités métier et expliquer les opérateurs utilisés.

**Réussite :** les trois situations sont distinguées correctement.

## Exercice 3 — État d'un système industriel (difficile)
Appliquer les règles dans cet ordre :
1. arrêt d'urgence si température > 90 OU pression > 8 ;
2. batterie faible si moteur actif ET batterie <= 20 ;
3. attention température si température > 70 ;
4. sinon système normal.

Déterminer un état textuel et l'afficher.

**Réussite :** les priorités sont respectées et l'état final est produit par une expression \`if / else if / else\` affectée à une variable.
