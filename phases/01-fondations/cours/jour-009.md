# Jour 009 — Tuples, tableaux et vecteurs de tuples

**Phase :** 1 — Fondations  
**Durée estimée :** 20 à 30 minutes  
**Environnement conseillé :** [Rust Playground](https://play.rust-lang.org/)

## Objectifs
- Créer et lire un tuple.
- Décomposer un tuple (*destructuring*) en variables.
- Distinguer un tuple, un tableau (array) et un vecteur (Vec).
- Parcourir une collection de tuples avec une boucle for.
- Combiner les données d'un tuple avec une fonction et une condition.
- Compter les éléments qui répondent à un critère.

## 1. Le tuple : regrouper plusieurs informations
Un tuple permet de regrouper plusieurs valeurs qui ne sont pas nécessairement du même type.

Exemple : une machine possède un identifiant entier, une température décimale et un état fonctionnel booléen.

~~~rust
let machine = (1, 65.0, true);
~~~

Les valeurs sont accessibles par leur position : machine.0 pour l'identifiant, machine.1 pour la température et machine.2 pour l'état fonctionnel. Les indices commencent à zéro.

On peut extraire les valeurs dans des variables nommées :

~~~rust
let machine = (1, 65.0, true);
let (id, temperature, fonctionnelle) = machine;

println!("Machine {}", id);
println!("Température : {}", temperature);
println!("Fonctionnelle : {}", fonctionnelle);
~~~

Cette opération s'appelle la décomposition (*destructuring*). Le tuple a une structure fixe : on ne peut pas lui ajouter un quatrième champ avec push().

## 2. Tableau et Vec : plusieurs tuples
Un tableau (array) contient un nombre fixe d'éléments, tous du même type. Un Vec contient également des éléments du même type, mais sa taille peut évoluer.

Un tableau peut contenir plusieurs tuples :

~~~rust
let machines = [
    (1, 65.0, true),
    (2, 85.0, true),
    (3, 72.0, false),
];
~~~

On peut parcourir cette collection en décomposant directement chaque tuple :

~~~rust
for (id, temperature, fonctionnelle) in machines {
    println!("Machine {} : {}", id, temperature);
}
~~~

À chaque passage, la boucle extrait les trois valeurs du tuple courant. Les variables correspondent à la machine traitée pendant cette itération.

## 3. Utiliser un Vec quand la liste évolue
Lorsque le nombre de machines peut changer, un Vec est adapté :

~~~rust
let mut machines = vec![
    (1, 65.0, true),
    (2, 85.0, true),
    (3, 72.0, false),
];

machines.push((4, 55.0, true));
~~~

- vec! crée un vecteur.
- mut autorise sa modification.
- push() ajoute un élément à la fin.

Le type des éléments doit rester cohérent : ici, chaque élément est un tuple composé d'un entier, d'un flottant et d'un booléen.

## 4. Combiner une fonction et une condition
Une fonction peut recevoir les informations nécessaires à sa décision et retourner un booléen.

Exemple : une machine est conforme si sa température ne dépasse pas 80 °C et si elle est fonctionnelle.

~~~rust
fn est_conforme(temperature: f64, fonctionnelle: bool) -> bool {
    temperature <= 80.0 && fonctionnelle
}
~~~

L'expression finale produit directement true ou false. Il n'est pas nécessaire d'écrire un if qui retourne explicitement ces deux valeurs.

On peut utiliser le résultat dans une condition :

~~~rust
if est_conforme(temperature, fonctionnelle) {
    println!("Machine {} : OK", id);
} else {
    println!("Machine {} : DEFAUT", id);
}
~~~

Rappel : && signifie ET ; || signifie OU ; ! inverse un booléen.

Attention aux types numériques : 80 est un entier, tandis que 80.0 est un flottant. Pour comparer avec une température de type f64, utilise 80.0.

## 5. Compter pendant un parcours
On peut maintenir des compteurs avant la boucle et les modifier à chaque itération :

~~~rust
let mut conformes = 0;
let mut defauts = 0;
~~~

- conformes += 1 ajoute une unité au compteur des machines conformes.
- defauts += 1 ajoute une unité au compteur des machines en défaut.

Après la boucle, on affiche le bilan. Les compteurs doivent être déclarés avec mut, car leurs valeurs évoluent.

## 6. Tuple ou struct ?
Les tuples sont pratiques pour regrouper rapidement quelques valeurs. Mais quand les données représentent un objet métier avec plusieurs propriétés, une struct rend le code plus explicite :

~~~rust
struct Machine {
    id: i32,
    temperature: f64,
    fonctionnelle: bool,
}
~~~

Avec une structure, on accède aux champs par leur nom plutôt que par leur position. Les struct seront étudiées plus en détail dans une prochaine séance ; ici, retiens simplement pourquoi elles deviennent utiles lorsque le modèle de données grandit.

## Erreurs fréquentes
- Décomposer le tableau lui-même comme s'il s'agissait d'un tuple unique : la décomposition doit porter sur chaque élément parcouru par la boucle.
- Décomposer les variables avant la boucle puis les utiliser comme si elles représentaient chaque élément.
- Comparer un flottant à un entier, par exemple temperature > 80 : utilise 80.0.
- Afficher true ou false alors que l'objectif est d'afficher un état métier lisible comme OK ou DEFAUT.
- Oublier mut sur un vecteur ou un compteur qui doit être modifié.
- Afficher le bilan à l'intérieur de la boucle alors qu'il doit être affiché une seule fois après le parcours.

## Critères de réussite
Tu dois être capable de créer un tuple, de le décomposer, de parcourir un tableau ou un vecteur de tuples, d'appeler une fonction de décision et d'exploiter son booléen de retour. Tu dois également savoir mettre à jour des compteurs dans une boucle.

Les trois exercices de cette séance sont consignés dans le fichier séparé ../exercices/jour-009-exercices.md. Ne passe aux exercices qu'après la pause questions.

## Pause avant les exercices
As-tu des questions ? Souhaites-tu que je réexplique un point ou que je donne un autre exemple ? Les exercices ne commencent qu'une fois tes questions traitées et lorsque tu indiques être prêt.
