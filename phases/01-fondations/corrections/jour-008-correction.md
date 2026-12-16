# Jour 008 — Correction

**Statut : validé le 16 décembre 2026.** Les trois exercices ont été réalisés par l'apprenant, avec plusieurs corrections guidées pour le troisième.

Cette correction distingue les solutions de référence des démarches et difficultés réellement observées.

## Exercice 1 — Saluer plusieurs personnes

Solution finale de référence :

```rust
fn salutation(nom: &str) {
    println!("Bonjour {} !", nom);
}

fn main() {
    let prenom1: &str = "Julien";
    let prenom2: &str = "Albert";
    let prenom3: &str = "Robert";

    salutation(prenom1);
    salutation(prenom2);
    salutation(prenom3);
}
```

**Démarche observée :**
- Première tentative : fonction correcte et un seul appel.
- Après rappel de la consigne, l'apprenant a déclaré trois variables `&str` et appelé trois fois la même fonction.
- **Exercice 1 validé.**

Notions démontrées : déclaration d'une fonction, paramètre `&str`, passage d'arguments et réutilisation d'une fonction.

## Exercice 2 — Calculer puis afficher

Solution de référence idiomatique :

```rust
fn additionner(a: i32, b: i32) -> i32 {
    a + b
}

fn multiplier(a: i32, b: i32) -> i32 {
    a * b
}

fn afficher(nombre: i32) {
    println!("{}", nombre);
}

fn main() {
    let nombre1 = 15;
    let nombre2 = 25;

    let resultat = additionner(nombre1, nombre2);
    afficher(resultat);

    let resultat = multiplier(nombre1, nombre2);
    afficher(resultat);
}
```

Résultats : addition = `40`, multiplication = `375`.

**Démarche observée :**
- Première version : les calculs étaient corrects et retournaient bien un `i32`, mais les fonctions affichaient aussi leur résultat et les valeurs retournées n'étaient pas stockées dans `main`.
- Après clarification de la consigne, l'apprenant a déplacé l'affichage dans une fonction séparée, stocké chaque valeur retournée dans `resultat` et réutilisé les deux variables d'entrée.
- La version finale appelait correctement `additionner(nombre1, nombre2)` et `multiplier(nombre1, nombre2)`.
- L'apprenant a utilisé le nom `Afficher` ; la convention Rust est le `snake_case`, donc `afficher`. Cette remarque de style ne remet pas en cause la logique de l'exercice.
- **Exercice 2 validé.**

Notions démontrées : type de retour `-> i32`, expression finale sans point-virgule, récupération du résultat et séparation du calcul et de l'affichage.

## Exercice 3 — Contrôle qualité industriel

Solution finale de référence, proche du code validé :

```rust
fn verifier_piece(id: i32, temperature: f32, fonctionnelle: bool) -> bool {
    temperature <= 80.0 && fonctionnelle
}

fn main() {
    let pieces = [
        (1, 65.0, true),
        (2, 85.0, true),
        (3, 60.0, false),
        (4, 80.0, true),
    ];

    for (id, temperature, fonctionnelle) in pieces {
        let resultat = verifier_piece(id, temperature, fonctionnelle);

        if resultat {
            println!("Pièce {} : {} °C : ACCEPTÉE", id, temperature);
        } else {
            println!("Pièce {} : {} °C : REJETÉE", id, temperature);
        }
    }
}
```

Sortie attendue :

```text
Pièce 1 : 65 °C : ACCEPTÉE
Pièce 2 : 85 °C : REJETÉE
Pièce 3 : 60 °C : REJETÉE
Pièce 4 : 80 °C : ACCEPTÉE
```

**Démarche et difficultés observées :**
1. L'apprenant a correctement identifié le contrôle de seuil, mais a d'abord inversé le sens de la comparaison avec `>` au lieu de vérifier `<= 80.0`.
2. Il a proposé spontanément une boucle `for` et un tableau de tuples pour éviter de répéter quatre appels. Cette extension a été encouragée après avoir rappelé que la boucle n'était pas obligatoire pour l'exercice.
3. La difficulté principale a été de comprendre que chaque élément parcouru était un tuple contenant trois valeurs, alors que la fonction attendait trois arguments séparés.
4. Le mécanisme a été acquis en décomposant le tuple directement dans la boucle : `for (id, temperature, fonctionnelle) in pieces`.
5. L'apprenant a ensuite transmis les variables dans le bon ordre avec `verifier_piece(id, temperature, fonctionnelle)`, récupéré le booléen et utilisé `if / else` dans la boucle.
6. La première condition ne vérifiait que la température. Après un dernier rappel, l'apprenant a ajouté le contrôle du paramètre `fonctionnelle` avec l'opérateur logique `&&`.
7. La fonction finale retourne directement `temperature <= 80.0 && fonctionnelle`, sans `if / else` superflu.
8. Le programme complet a été fourni et les quatre résultats attendus ont été confirmés. L'apprenant a aussi amélioré l'affichage en ajoutant la température.

**Remarque technique :** le paramètre `id` est conservé dans la signature demandée mais n'est pas utilisé dans le corps de la fonction. Rust peut donc émettre un avertissement de variable inutilisée. Dans un vrai programme, si l'identifiant n'est pas nécessaire à la décision, on le retirerait de la signature ou on le nommerait explicitement `_id` si la signature devait le conserver.

- **Exercice 3 validé.**

## Bilan pédagogique du Jour 008

**Jour 008 validé — trois exercices réussis.**

Compétences démontrées :
- déclarer des fonctions avec `fn` ;
- définir des paramètres typés et transmettre les arguments dans le bon ordre ;
- retourner un `i32` ou un `bool` ;
- comprendre que l'expression finale sans point-virgule fournit la valeur de retour ;
- récupérer une valeur retournée dans une variable ;
- distinguer calcul et affichage ;
- combiner deux critères avec `&&` ;
- parcourir un tableau de tuples avec `for`, décomposer chaque tuple en variables et transmettre ces variables à une fonction ;
- utiliser le booléen retourné dans une condition `if / else`.

### Points à réactiver

- Passage de plusieurs arguments et correspondance avec les paramètres.
- Décomposition d'un tuple dans une boucle.
- Différence entre une fonction qui affiche et une fonction qui retourne une valeur.
- Portée des variables déclarées dans un bloc.
- Expression finale et effet du point-virgule.
- Conventions de nommage Rust (`snake_case`) et avertissements du compilateur.

Le guidage a été particulièrement important sur l'exercice 3. L'apprenant a toutefois terminé en produisant lui-même la décomposition du tuple, l'appel à trois arguments et la condition métier complète. Prévoir des rappels pratiques espacés plutôt que considérer ces notions comme définitivement automatisées.

**Prochaine séance : Jour 009**, selon le programme de la Phase 1. Ne pas anticiper son contenu avant de relire le programme et les conventions.
