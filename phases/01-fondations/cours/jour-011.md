# Jour 011 — Implémenter des méthodes et comprendre `self`

## Objectifs

À la fin de cette séance, savoir :
- associer des fonctions et des méthodes à une structure avec `impl` ;
- distinguer une fonction associée d'une méthode appelée sur une instance ;
- choisir entre `&self`, `&mut self` et `self` ;
- utiliser `Self` pour désigner le type actuellement implémenté ;
- écrire des méthodes qui respectent des règles métier simples ;
- comprendre une méthode qui consomme l'instance et transfère sa propriété.

Contexte : un capteur dans une carte électronique ou un système de supervision industriel.

## 1. Associer du comportement à une structure : `impl`

Jusqu'ici, les fonctions étaient écrites séparément des structures. Rust permet de regrouper les fonctions liées à un type dans un bloc `impl`.

```rust
struct Capteur {
    numero: u32,
    temperature: f32,
    actif: bool,
}

impl Capteur {
    // Les fonctions et méthodes liées à Capteur sont placées ici.
}
```

On peut lire `impl Capteur` comme : « j'implémente le comportement du type Capteur ».

La structure décrit les données ; le bloc `impl` décrit ce que l'on peut faire avec ces données.

## 2. Fonction associée : créer une instance

Une fonction associée appartient au type, mais ne reçoit pas automatiquement une instance. Elle est souvent utilisée pour construire une valeur.

```rust
impl Capteur {
    fn nouvelle(numero: u32) -> Self {
        Self {
            numero,
            temperature: 20.0,
            actif: false,
        }
    }
}
```

Appel :

```rust
let capteur = Capteur::nouvelle(3);
```

À retenir :
- `Capteur::nouvelle(3)` utilise `::), car on appelle une fonction associée au type ;
- `Self` désigne ici le type `Capteur` ;
- la fonction retourne une nouvelle instance de ce type.

Cette fonction est une convention fréquente de construction, mais le nom `nouvelle` n'est pas un mot réservé du langage.

## 3. Méthode de consultation : `&self`

Une méthode reçoit une instance. Le paramètre `&self` signifie que la méthode emprunte l'instance en lecture seule.

```rust
impl Capteur {
    fn afficher(&self) {
        println!("Numéro : {}", self.numero);
        println!("Température : {} °C", self.temperature);
        println!("Actif : {}", self.actif);
    }
}
```

Appel :

```rust
capteur.afficher();
```

Le point `.` indique que l'on appelle une méthode sur une instance.

La méthode peut lire les champs, mais elle ne peut pas les modifier à travers `&self`. L'appelant conserve la propriété du capteur et peut continuer à l'utiliser.

## 4. Méthode de modification : `&mut self`

Pour modifier l'instance, la méthode doit recevoir un emprunt mutable.

```rust
impl Capteur {
    fn activer(&mut self) {
        self.actif = true;
    }
}
```

La variable appelante doit elle aussi être mutable :

```rust
let mut capteur = Capteur::nouvelle(3);
capteur.activer();
```

Ici :
- `&mut self` autorise la méthode à modifier l'instance ;
- `let mut capteur` autorise l'appelant à prêter cette instance de manière mutable.

Une méthode de mise à jour peut aussi appliquer une règle métier avant de modifier les données :

```rust
fn modifier_temperature(&mut self, temperature: f32) {
    if temperature >= -40.0 && temperature <= 125.0 {
        self.temperature = temperature;
    } else {
        println!("Température hors limites !");
    }
}
```

La condition utilise `&&`, qui signifie ET : la température doit respecter les deux bornes. Si la valeur est invalide, l'affectation n'est pas exécutée et la température précédente est conservée.

## 5. Une commande idempotente

Une commande de désactivation doit imposer l'état désactivé. Elle ne doit pas inverser l'état à chaque appel.

```rust
fn desactiver(&mut self) {
    if self.actif {
        self.actif = false;
        println!("Capteur {} désactivé", self.numero);
    } else {
        println!("Capteur {} déjà désactivé", self.numero);
    }
}
```

Pourquoi ne pas écrire `self.actif = !self.actif` ?

- `self.actif = false` impose l'état demandé ;
- `self.actif = !self.actif` inverse l'état : c'est une bascule (*toggle*).

Une commande idempotente produit le même état final lorsqu'on la répète. Désactiver un capteur déjà désactivé le laisse désactivé. C'est une propriété utile pour les commandes de supervision et d'automatisme.

## 6. Prendre possession de l'instance : `self`

Une méthode peut recevoir `self` sans référence :

```rust
fn archiver(self) {
    println!("Capteur {} archivé", self.numero);
}
```

Appel :

```rust
capteur.archiver();
```

Ici, la méthode prend possession de l'instance. Pour un type qui n'est pas `Copy`, la valeur est déplacée (*move*) vers la méthode. Après cet appel, l'ancienne variable `capteur` ne peut plus être utilisée.

Pour observer cette règle, essayer volontairement :

```rust
capteur.archiver();
capteur.afficher(); // erreur attendue : capteur a été déplacé
```

Le compilateur doit refuser la seconde utilisation. C'est une protection : il empêche d'utiliser une valeur dont la propriété a déjà été transférée.

Attention : cet exemple sert à apprendre l'ownership. Dans une application réelle, une opération appelée « archiver » n'a pas nécessairement besoin de consommer l'objet. Le choix de `self`, `&self` ou `&mut self` dépend du contrat réel de la méthode.

## 7. Tableau de décision

| Écriture | Intention | Conséquence |
|---|---|---|
| `&self` | Je consulte | Emprunt immuable, l'instance reste utilisable. |
| `&mut self` | Je modifie | Emprunt mutable exclusif pendant l'appel. |
| `self` | Je prends possession | La propriété est déplacée si le type n'est pas `Copy`. |

Autres repères :
- `Self` désigne le type actuellement implémenté ;
- `Type::fonction()` appelle une fonction associée ;
- `instance.methode()` appelle une méthode ;
- les noms de fonctions et méthodes suivent généralement la convention `snake_case`.

## À retenir

Une structure rassemble des données. Avec `impl`, on lui associe les opérations qui ont du sens pour ces données.

Le choix du récepteur est une décision de conception :
- lire sans modifier : `&self` ;
- modifier sans prendre la propriété : `&mut self` ;
- consommer l'instance : `self`.

## Pause — questions avant les exercices

Avant de commencer les exercices, prendre le temps de poser les questions éventuelles sur `impl`, `Self`, `::`, le point `.`, `&self`, `&mut self`, `self` et l'idempotence.
