# Jour 009 — Énoncés des exercices

Environnement conseillé : [Rust Playground](https://play.rust-lang.org/)

**Statut :** les trois exercices ont été réalisés et validés le 17 décembre 2026.

## Exercice 1 — Une machine (simple)
Créer un tuple représentant une machine avec les valeurs suivantes :
- identifiant : 42 ;
- température : 68.5 ;
- état fonctionnel : true.

Décomposer le tuple dans trois variables nommées id, temperature et fonctionnelle, puis afficher chacune des valeurs.

**Réussite :** les trois valeurs sont correctement extraites et affichées.

## Exercice 2 — Parc de cinq machines (moyen)
Créer un tableau contenant les cinq tuples suivants :

| ID | Température | Fonctionnelle |
|---:|---:|---|
| 1 | 65.0 | true |
| 2 | 85.0 | true |
| 3 | 72.0 | false |
| 4 | 90.0 | true |
| 5 | 60.0 | true |

Parcourir le tableau avec une boucle for et décomposer chaque tuple dans les variables id, temperature et fonctionnelle.

Afficher une alerte si la température dépasse 80 °C ou si la machine n'est pas fonctionnelle. Sinon, afficher que la machine est OK.

**Réussite :** les machines 2, 3 et 4 déclenchent une alerte ; les machines 1 et 5 sont indiquées OK.

## Exercice 3 — Supervision d'un parc dynamique (difficile)
Créer un Vec mutable contenant ces trois machines :

~~~rust
(1, 65.0, true),
(2, 85.0, true),
(3, 72.0, false),
~~~

Ajouter une quatrième machine avec push() :

~~~rust
(4, 55.0, true)
~~~

Écrire une fonction :

~~~rust
fn est_conforme(temperature: f64, fonctionnelle: bool) -> bool
~~~

La machine est conforme uniquement si sa température est inférieure ou égale à 80 °C et si elle est fonctionnelle.

Dans main() :
1. déclarer deux compteurs mutables : conformes et defauts, initialisés à zéro ;
2. parcourir le vecteur avec for en décomposant chaque tuple ;
3. appeler est_conforme pour chaque machine ;
4. afficher Machine ID : OK ou Machine ID : DEFAUT ;
5. incrémenter le compteur correspondant ;
6. après la boucle, afficher le nombre de machines conformes et en défaut.

Sortie attendue :

~~~text
Machine 1 : OK
Machine 2 : DEFAUT
Machine 3 : DEFAUT
Machine 4 : OK

-------------------------
Machines conformes : 2
Machines en défaut : 2
~~~

**Contraintes :** utiliser Vec, mut, push(), tuples, for avec décomposition, la fonction de décision, le booléen retourné et les deux compteurs. Ne pas utiliser de struct à ce stade.

**Réussite :** le programme affiche les quatre états et le bilan attendu.
