# Jour 007 — Chaînes de caractères : String et &str

- **Phase :** 1 — Fondations
- **Prérequis :** Jours 001 à 006
- **Durée :** 20 à 30 minutes
- **Environnement :** [Rust Playground](https://play.rust-lang.org/)

## Objectifs
Distinguer une chaîne littérale \`&str\` d'une chaîne possédée et modifiable \`String\`, créer et afficher des chaînes, et découvrir les opérations simples courantes.

## 1. Pourquoi deux types de chaînes ?

En Rust, on rencontre souvent deux types :
- \`&str\` : une vue/référence vers du texte UTF-8 ; très souvent utilisé pour les textes littéraux et les paramètres de fonctions ;
- \`String\` : une chaîne possédée, stockée dans une zone mémoire dynamique et modifiable.

Exemple :

\`\`\`rust
let nom: &str = "Alex";
let mut message: String = String::from("Bonjour");

message.push_str(" ");
message.push_str(nom);

println!("{}", message);
\`\`\`

Le texte littéral \`"Alex"\` est ici utilisé comme \`&str\`. \`String::from(...)\` crée une \`String\` possédée. \`push_str\` ajoute du texte à la fin.

## 2. Comprendre avec une analogie

Imagine un document :
- \`&str\`, c'est comme consulter un extrait de texte déjà existant : on le lit, mais on ne possède pas le document et on ne le modifie pas à travers cette vue ;
- \`String\`, c'est comme posséder son propre document : on peut l'allonger ou le modifier avec les opérations adaptées.

Cette analogie aide à comprendre la différence de rôle, mais ne décrit pas toutes les règles mémoire de Rust. L'ownership et l'emprunt seront approfondis dans la phase suivante.

## 3. Créer une String

Méthodes courantes :

\`\`\`rust
let a = String::from("Rust");
let b = " est intéressant".to_string();
let mut c = String::new();

c.push_str("Bonjour");
c.push('!');
\`\`\`

- \`String::from("texte")\` crée une chaîne possédée à partir d'un texte.
- \`to_string()\` produit également une \`String\`.
- \`String::new()\` crée une chaîne vide.
- \`push_str(&str)\` ajoute une tranche de texte.
- \`push(char)\` ajoute un caractère.

## 4. Longueur et UTF-8

Une chaîne Rust est encodée en UTF-8. La méthode \`len()\` d'une \`String\` renvoie un nombre d'octets, pas nécessairement le nombre de caractères visibles.

\`\`\`rust
let texte = String::from("été");
println!("Octets : {}", texte.len());
\`\`\`

Les lettres accentuées peuvent occuper plusieurs octets. Il ne faut donc pas supposer que le nombre d'octets est toujours égal au nombre de caractères.

On ne peut pas accéder à une chaîne avec un indice comme on le fait avec un tableau (\`texte[0]\` n'est pas autorisé). Pour parcourir les caractères, on peut utiliser \`chars()\` :

\`\`\`rust
for caractere in texte.chars() {
    println!("{}", caractere);
}
\`\`\`

## 5. Concaténer du texte

Pour assembler du texte, on peut utiliser \`push_str\` ou l'opérateur \`+\` dans des cas simples. L'opérateur \`+\` a des règles d'emprunt spécifiques que nous approfondirons avec l'ownership ; pour l'instant, préférer \`push_str\` pour rendre l'action explicite.

\`\`\`rust
let prenom = "Alex";
let mut salutation = String::from("Bonjour ");
salutation.push_str(prenom);
salutation.push('!');

println!("{}", salutation);
\`\`\`

## 6. Quand utiliser quoi ?

| Besoin | Type courant |
|---|---|
| Texte littéral fixe | \`&str\` |
| Lire une chaîne sans la modifier ni la posséder | \`&str\` |
| Construire ou modifier un texte | \`String\` |
| Ajouter du texte avec \`push_str\` | \`String\` |

Ne cherche pas encore à maîtriser toutes les règles de durée de vie ou de transfert de propriété. Le but de cette séance est de reconnaître les deux types et de savoir dans quel cas chacun est utile.

## 7. Erreurs fréquentes
- Croire que \`String\` et \`&str\` sont interchangeables dans tous les contextes.
- Penser que \`len()\` compte toujours les caractères visibles.
- Essayer d'accéder à une chaîne avec un indice numérique.
- Oublier qu'une \`String\` doit être mutable pour être modifiée.
- Confondre un caractère (\`char\`) et une chaîne (\`String\` ou \`&str\`).

## 8. Avant les exercices
Les énoncés sont séparés dans \`../exercices/jour-007-exercices.md\`.

**Pause obligatoire :** as-tu des questions sur \`String\`, \`&str\`, UTF-8 ou les opérations d'ajout de texte ? Souhaites-tu d'autres exemples avant les exercices ?
