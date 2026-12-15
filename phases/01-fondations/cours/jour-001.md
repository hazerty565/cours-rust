# Jour 001 — Découvrir Rust et son cycle de compilation

- **Phase :** 1 — Fondations
- **Prérequis :** aucun
- **Durée estimée :** 20 à 30 minutes
- **Environnement :** [Rust Playground](https://play.rust-lang.org/)

## Objectifs pédagogiques

À la fin de cette séance, savoir :
- expliquer à quoi sert Rust et citer quelques domaines d'utilisation ;
- distinguer code source, compilation et exécution ;
- reconnaître la fonction d'entrée `main` ;
- afficher du texte avec la macro `println!` ;
- utiliser un retour à la ligne dans une chaîne avec `\n`.

## 1. Découvrir Rust

Rust est un langage de programmation compilé, conçu pour produire des programmes performants tout en offrant de solides garanties de sûreté mémoire.

On le rencontre notamment dans :
- les outils système et les programmes en ligne de commande ;
- les serveurs et services réseau ;
- les applications nécessitant de bonnes performances ;
- les systèmes embarqués, selon la plateforme et les bibliothèques disponibles.

Rust ne repose pas sur un ramasse-miettes (*garbage collector*) pour gérer automatiquement la mémoire à l'exécution. Il vérifie de nombreuses règles de sécurité pendant la compilation. Nous étudierons plus tard le système d'ownership (*propriété*), qui joue un rôle central dans ces garanties.

## 2. Du code source au programme

Un fichier Rust contient du code source, généralement avec l'extension `.rs`. Pour un programme très simple, on peut commencer avec un fichier `main.rs`.

Le déroulement général est le suivant :

1. On écrit le code source.
2. Le compilateur Rust vérifie le programme et le compile.
3. Si la compilation réussit, elle produit un exécutable adapté à la cible.
4. On lance cet exécutable : c'est l'exécution du programme.

Le compilateur peut refuser le programme lorsqu'il détecte une erreur. Ses messages indiquent généralement le fichier, la ligne et une explication permettant de corriger le problème.

Le compilateur principal s'appelle `rustc`. Dans les projets réels, on utilise très souvent Cargo, l'outil qui organise les projets, lance la compilation et gère les dépendances. Cargo sera étudié plus tard.

## 3. La fonction principale : `main`

Voici notre premier programme :

```rust
fn main() {
    println!("Bonjour Rust !");
}
```

Décortiquons-le :

- `fn` est le mot-clé qui sert à déclarer une fonction.
- `main` est le nom de la fonction principale.
- `()` indique ici qu'elle ne reçoit aucun paramètre.
- `{` ouvre le bloc de la fonction.
- `}` ferme ce bloc.

Pour un programme exécutable Rust classique, la fonction `main` est le point d'entrée : l'exécution du programme commence par elle.

Un programme peut contenir plusieurs fonctions. Elles ne sont pas toutes exécutées automatiquement : le programme commence par `main`, puis suit les instructions et appels de fonctions.

## 4. Afficher du texte avec `println!`

La ligne :

```rust
println!("Bonjour Rust !");
```

affiche le texte dans la console, puis passe automatiquement à la ligne suivante.

Le point d'exclamation fait partie de la syntaxe : `println!` est une **macro**, et non une fonction classique. Une macro permet notamment de générer du code à partir de son invocation. Nous approfondirons ce mécanisme dans une séance ultérieure.

On peut afficher plusieurs lignes avec plusieurs appels :

```rust
fn main() {
    println!("Bonjour Rust !");
    println!("Je commence à apprendre Rust !");
    println!("Mon premier programme fonctionne.");
}
```

On peut aussi utiliser une seule macro et insérer le caractère spécial `\n` dans la chaîne :

```rust
fn main() {
    println!("Bonjour Rust !\nJe commence à apprendre Rust !\nMon premier programme fonctionne.");
}
```

Les deux programmes affichent les mêmes lignes. Plusieurs appels peuvent être plus faciles à modifier séparément ; une seule chaîne peut être pratique pour un petit bloc de texte.

## 5. Le point-virgule

Dans les exemples précédents, chaque appel à `println!` se termine par un point-virgule :

```rust
println!("Bonjour Rust !");
```

Le point-virgule marque ici la fin de l'instruction. Il faut prendre l'habitude de le placer après les appels de macros et la plupart des instructions que nous écrirons.

Rust distingue les instructions et les expressions. Certaines expressions peuvent être utilisées sans point-virgule, notamment lorsqu'elles fournissent la valeur de retour d'un bloc ou d'une fonction. Cette distinction sera étudiée lorsque nous aborderons les fonctions et les valeurs de retour.

## 6. Utiliser Rust Playground

Pour cette première séance, aucun projet local n'est nécessaire.

1. Ouvrir [Rust Playground](https://play.rust-lang.org/).
2. Remplacer le code présent par l'exemple.
3. Cliquer sur **Run**.
4. Lire le résultat dans la zone de sortie.

Le Playground convient aux petits exemples autonomes. Il ne remplace pas un environnement local pour les projets multi-fichiers, les dépendances, les accès au système ou les programmes destinés à une carte embarquée.

## 7. Erreurs fréquentes à repérer

### Oublier le point-virgule

```rust
fn main() {
    println!("Bonjour Rust !")
}
```

Dans cet exemple, le point-virgule manque après l'appel à `println!`. Le compilateur signale une erreur et indique où regarder.

### Mal fermer les accolades

Chaque `{` doit avoir une accolade fermante `}` correspondante. Vérifier l'ouverture et la fermeture du bloc `main`.

### Confondre le nom de la macro

Le nom correct est `println!` (avec les lettres dans cet ordre), et non `printnl!`.

## 8. Exercices

Réaliser les exercices dans Rust Playground. Les corrections ne sont pas incluses dans ce fichier : elles sont conservées séparément après la tentative.

### Exercice 1 — Afficher trois lignes (simple)

Écrire un programme qui affiche exactement trois lignes :

```text
Bonjour !
Je commence à apprendre Rust.
Mon premier programme fonctionne.
```

Utiliser `println!`. Plusieurs appels ou un seul appel contenant `\n` sont acceptés.

**Réussite :** les trois lignes apparaissent dans le bon ordre et le programme compile.

### Exercice 2 — Expliquer le programme (moyen)

Répondre avec ses propres mots :

1. À quoi sert `fn main()` ?
2. Quel est le rôle de `println!` ?
3. Pourquoi utilise-t-on `;` à la fin de l'instruction ?

**Réussite :** expliquer le point d'entrée, l'affichage par macro et la terminaison de l'instruction.

### Exercice 3 — Présenter son profil (difficile)

Écrire un programme qui affiche le bloc suivant, en respectant l'ordre des informations :

```text
=== Mon profil ===
Langage : Rust
Niveau : Débutant
Objectif : Programmer des applications système
=================
```

**Réussite :** le programme compile et affiche les cinq lignes dans le bon ordre.

## Critères de validation du cours

La séance est validée lorsque l'apprenant sait :
- décrire simplement le rôle du compilateur ;
- identifier `main` comme point d'entrée d'un programme exécutable classique ;
- expliquer que `println!` est une macro d'affichage ;
- utiliser `\n` pour insérer un retour à la ligne ;
- produire et exécuter un petit programme qui affiche plusieurs lignes.
## Pause avant les exercices

Les trois énoncés sont conservés séparément dans `../exercices/jour-001-exercices.md`.

**Pause obligatoire :** as-tu des questions sur les notions de ce cours ? Souhaites-tu une explication ou un exemple supplémentaire ? Les exercices ne seront proposés qu'après cette étape, lorsque tu seras prêt.

## Critères de validation du cours

La séance est validée lorsque l'apprenant sait :
- décrire simplement le rôle du compilateur ;
- identifier `main` comme point d'entrée d'un programme exécutable classique ;
- expliquer que `println!` est une macro d'affichage ;
- utiliser `\n` pour insérer un retour à la ligne ;
- produire et exécuter un petit programme qui affiche plusieurs lignes.

