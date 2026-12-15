# Jour 007 — Correction

**Statut : validé le 15 décembre 2026.**

Les trois exercices ont été réalisés et corrigés pendant la séance. Cette correction conserve les solutions de référence et les points pédagogiques observés.

## Exercice 1 — Manipuler une String

Solution de référence :

```rust
fn main() {
    let mut nom = String::from("Julien");
    nom.push_str(" Martin");

    println!("Nom : {}", nom);
    println!("Taille : {}", nom.len());
    println!("Contient Martin : {}", nom.contains("Martin"));
}
```

- Exercice réussi.
- Compréhension vérifiée de la différence entre `push()` (un caractère `char`) et `push_str()` (une tranche de texte `&str`).
- Résultat : la chaîne contient « Martin » et sa longueur UTF-8 est de 13 octets.

## Exercice 2 — Emprunts immuables et mutables

Solution de référence :

```rust
fn afficher_nom(nom: &str) {
    println!("Bonjour {}", nom);
}

fn ajouter_suffixe(nom: &mut String) {
    nom.push_str(" - Développeur Rust");
}

fn main() {
    let mut nom = String::from("Julien");

    afficher_nom(&nom);
    ajouter_suffixe(&mut nom);
    println!("{}", nom);
}
```

- Exercice réussi.
- L'utilisateur a compris pourquoi on passe `&nom` à une fonction qui lit le texte : cela emprunte la valeur sans transférer sa propriété.
- L'emprunt immuable puis l'emprunt mutable sont réalisés successivement, sans chevauchement.
- La variable propriétaire doit être déclarée mutable pour permettre la modification via `&mut`.

## Exercice 3 — Mini gestionnaire de messages

Solution finale validée :

```rust
fn afficher_messages(messages: &[String]) {
    for (nombre, message) in messages.iter().enumerate() {
        println!("{} : {}", nombre + 1, message);
    }
}

fn rechercher_message(messages: &[String], mot_cle: &str) -> bool {
    for message in messages {
        if message.contains(mot_cle) {
            return true;
        }
    }
    false
}

fn ajouter_message(messages: &mut Vec<String>, message: &str) {
    messages.push(message.to_string());
}

fn main() {
    let mut mots = vec![
        String::from("bonjour"),
        String::from("Apprentissage Rust"),
        String::from("Programmation embarquée"),
    ];

    ajouter_message(&mut mots, "Développement système avec Rust");
    afficher_messages(&mots);

    let trouve = rechercher_message(&mots, "Rust");
    println!("Recherche Rust : {}", trouve);
}
```

Résultat attendu :

```text
1 : bonjour
2 : Apprentissage Rust
3 : Programmation embarquée
4 : Développement système avec Rust
Recherche Rust : true
```

### Démarche et difficultés rencontrées

- `afficher_messages(&[String])` : réalisé correctement avec `.iter().enumerate()` et une numérotation à partir de 1.
- `rechercher_message(&[String], &str) -> bool` : plusieurs tentatives ont été nécessaires. L'utilisateur a d'abord évalué `contains()` sans exploiter son résultat, puis a placé `return true` sans condition. Après explication du retour anticipé et du rôle de `if`, il a écrit seul la version correcte avec une boucle `for`.
- Une seconde forme avec `.iter().any(|message| message.contains(mot_cle))` a également été comprise et comparée à la boucle explicite.
- `ajouter_message(&mut Vec<String>, &str)` : l'utilisateur a identifié `.push()`, puis a corrigé le placement de `.to_string()`. Il a finalement utilisé le paramètre `message` au lieu d'une chaîne codée en dur.
- Intégration dans `main()` : correction de `let` en `let mut` pour autoriser l'emprunt mutable, transmission des deux arguments à `ajouter_message()`, puis affichage et recherche dans le vecteur mis à jour.

### Questions complémentaires et consolidation

- Différence entre `String` (chaîne possédée et modifiable) et `&str` (vue empruntée sur du texte).
- Conversion d'un `&str` en `String` avec `.to_string()` ou `String::from()`.
- `push()` accepte un `char`, tandis que `push_str()` accepte un `&str`.
- `&[String]` permet de lire une collection sans en prendre possession.
- `&mut Vec<String>` permet de modifier le vecteur.
- `return true` quitte immédiatement toute la fonction ; si aucune correspondance n'est trouvée, la fonction retourne `false` après la boucle.
- Mini-QCM de consolidation : 3 réponses correctes sur 3.

### Bilan pédagogique

**Jour 007 validé — trois exercices réussis.**

La séance a demandé un accompagnement plus progressif que les précédentes, surtout pour raisonner sur la condition de recherche, le retour anticipé et la conversion du paramètre `&str` en `String` avant l'appel à `push()`. Les corrections ont été comprises et intégrées dans le programme final. Ne pas interpréter le besoin d'indices comme un échec : l'objectif était de construire le raisonnement et l'utilisateur a produit la version finale fonctionnelle.

Points à réactiver dans les prochaines séances : ownership et emprunts, distinction entre `String` et `&str`, mutabilité du propriétaire, slices, et méthodes d'itérateurs (`any`, `map`, `filter`, `find`).

- **Prochaine séance : Jour 008**, selon le programme de la Phase 1.
