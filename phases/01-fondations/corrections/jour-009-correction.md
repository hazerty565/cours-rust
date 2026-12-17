# Jour 009 — Correction

**Statut : validé le 17 décembre 2026.** Les trois exercices ont été réalisés et validés.

Cette correction distingue les solutions de référence des démarches réellement observées.

## Exercice 1 — Une machine

Solution finale réalisée :

~~~rust
fn main() {
    let machine = (42, 68.5, true);
    let (id, temperature, fonctionnelle) = machine;

    println!("ID : {}", id);
    println!("Température : {}", temperature);
    println!("Fonctionnelle : {}", fonctionnelle);
}
~~~

**Démarche observée :** l'apprenant a d'abord proposé une collection contenant un tuple et une boucle. Cette solution était valide pour plusieurs machines, mais plus complexe que nécessaire pour une seule. Il a ensuite écrit la version avec un tuple unique et sa décomposition, qui répond directement à l'objectif.

**Exercice 1 validé.**

## Exercice 2 — Parc de cinq machines

Solution finale réalisée :

~~~rust
fn main() {
    let machine = [
        (1, 65.0, true),
        (2, 85.0, true),
        (3, 72.0, false),
        (4, 90.0, true),
        (5, 60.0, true)
    ];

    for (id, temperature, fonctionnelle) in machine {
        if temperature > 80.0 || !fonctionnelle {
            println!("ID : {}", id);
            println!("Température : {}", temperature);
            println!("Fonctionnelle : {}", fonctionnelle);
        } else {
            println!("Machine {} : OK", id);
        }
    }
}
~~~

**Démarche et difficultés observées :**
- La première tentative décomposait le tableau comme s'il s'agissait d'un tuple unique. Il fallait décomposer chaque élément à l'intérieur de la boucle.
- L'apprenant a déplacé la décomposition dans le for et a terminé le programme.
- Le compilateur a signalé une comparaison entre un flottant et un entier lorsque le seuil était écrit 80. La comparaison a été corrigée en 80.0.
- L'apprenant a également constaté que 80. est une notation flottante valide ; 80.0 a été conservé pour la lisibilité.

**Exercice 2 validé.**

## Exercice 3 — Supervision d'un parc dynamique

Code final réalisé par l'apprenant :

~~~rust
fn est_conforme(temperature: f64, fonctionnelle: bool) -> bool {
    if temperature <= 80.0 && fonctionnelle {
        true
    } else {
        false
    }
}

fn main() {
    let mut machine = vec![
        (1, 65.0, true),
        (2, 85.0, true),
        (3, 72.0, false),
    ];

    machine.push((4, 55.0, true));

    let mut conformes = 0;
    let mut defauts = 0;

    for (id, temperature, fonctionnelle) in machine {
        if est_conforme(temperature, fonctionnelle) {
            println!("Machine {} : OK", id);
            conformes += 1;
        } else {
            println!("Machine {} : DEFAUT", id);
            defauts += 1;
        }
    }

    println!("\\n-------------------------");
    println!("Machines conformes : {}", conformes);
    println!("Machines en défaut : {}", defauts);
}
~~~

Sortie obtenue :

~~~text
Machine 1 : OK
Machine 2 : DEFAUT
Machine 3 : DEFAUT
Machine 4 : OK

-------------------------
Machines conformes : 2
Machines en défaut : 2
~~~

**Démarche observée :**
- La fonction de décision a été correctement écrite dès la première tentative.
- Le vecteur mutable et l'ajout de la quatrième machine avec push() étaient corrects.
- Les deux compteurs ont été déclarés correctement.
- L'apprenant avait oublié la suite du travail et ne se souvenait plus précisément de ce qui devait être affiché. Après rappel des étapes, il a ajouté l'affichage des états et l'incrémentation des compteurs dans les bonnes branches.
- Il a ensuite placé le bilan après la boucle, ce qui évite de l'afficher une fois par machine.
- Le programme final correspond exactement au résultat attendu.

**Amélioration idiomatique proposée après validation :** la fonction peut retourner directement l'expression booléenne :

~~~rust
fn est_conforme(temperature: f64, fonctionnelle: bool) -> bool {
    temperature <= 80.0 && fonctionnelle
}
~~~

Le code initial reste correct. La version courte évite simplement un if/else qui retourne true ou false sans ajouter de logique.

**Exercice 3 validé.**

## Bilan pédagogique du Jour 009

**Jour 009 validé — trois exercices réussis.**

Compétences démontrées :
- créer et accéder à un tuple ;
- décomposer un tuple dans des variables nommées ;
- distinguer un tuple unique d'une collection de tuples ;
- parcourir un tableau de tuples avec for ;
- utiliser || et ! pour exprimer une règle métier ;
- créer un Vec mutable et ajouter un élément avec push() ;
- décomposer chaque tuple directement dans la boucle ;
- appeler une fonction qui retourne un booléen ;
- utiliser le résultat dans un if/else ;
- incrémenter des compteurs pendant un parcours ;
- afficher un bilan après la boucle.

### Points à réactiver
- Déterminer si l'on traite un tuple unique ou une collection de tuples.
- Placer la décomposition dans la boucle lorsqu'on parcourt une collection.
- Choisir le type numérique cohérent dans les comparaisons (80.0 pour un flottant).
- Se rappeler la position des compteurs et du bilan : incrémenter dans la boucle, afficher le total après la boucle.
- Préférer une expression booléenne directe lorsque la fonction ne fait que retourner le résultat d'une condition.

### Suite du parcours
La Phase 1 — Fondations reste en cours. La prochaine séance sera le Jour 010, selon le programme et les prérequis. Les struct ont été présentées comme aperçu, mais ne sont pas considérées comme étudiées ni validées par cette séance.
