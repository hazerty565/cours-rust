# Jour 002 — Énoncés des exercices

Environnement : [Rust Playground](https://play.rust-lang.org/)

## Exercice 1 — Mon profil avec des variables (simple)
Déclarer quatre variables :
- \`nom\` : une chaîne contenant un prénom ;
- \`age\` : un entier non signé (\`u8\`) ;
- \`taille\` : un nombre décimal (\`f32\`) ;
- \`apprend_rust\` : un booléen (\`bool\`).

Afficher les quatre informations avec \`println!\`.

**Réussite :** les quatre variables sont déclarées avec les types demandés et affichées.

## Exercice 2 — Modifier une variable (moyen)
Déclarer \`temperature\` de type \`f32\`, initialisée à \`20.0\`. Afficher sa valeur, la modifier à \`25.5\`, puis afficher la nouvelle valeur.

**Réussite :** utiliser \`mut\` et conserver le même type lors de la réaffectation.

## Exercice 3 — Petit système de supervision (difficile)
Déclarer :
| Variable | Type | Valeur initiale |
|---|---|---:|
| \`temperature\` | \`f32\` | 22.5 |
| \`pression\` | \`f32\` | 1.8 |
| \`moteur_actif\` | \`bool\` | \`true\` |
| \`nombre_capteurs\` | \`u8\` | 4 |

Afficher l'état initial, modifier la température à \`28.5\`, désactiver le moteur, puis afficher le nouvel état. Expliquer quelles variables nécessitent \`mut\`.

**Réussite :** états initial et final affichés ; mutabilité justifiée.
