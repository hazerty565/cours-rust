# Jour 004 — Conditions : if, else if et else

- **Phase :** 1 — Fondations
- **Prérequis :** Jours 002 et 003
- **Durée :** 20 à 30 minutes
- **Environnement :** [Rust Playground](https://play.rust-lang.org/)

## Objectifs
Écrire des branchements conditionnels, combiner plusieurs critères et comprendre l'ordre d'évaluation des branches.

## 1. Une décision simple

Dans la vie courante : « Si la température dépasse 30 °C, afficher Surchauffe ; sinon, afficher Température normale. »

En pseudo-code :

\`\`\`text
SI temperature > 30
    afficher "Surchauffe"
SINON
    afficher "Température normale"
FIN SI
\`\`\`

En Rust :

\`\`\`rust
let temperature = 32.0;

if temperature > 30.0 {
    println!("Surchauffe");
} else {
    println!("Température normale");
}
\`\`\`

La condition placée après \`if\` doit être de type \`bool\`. Rust n'accepte pas une valeur numérique comme condition implicite.

## 2. Plusieurs cas avec else if

On peut tester plusieurs intervalles. L'ordre est important : dès qu'une branche est vraie, son bloc est exécuté et les branches suivantes de cette chaîne sont ignorées.

\`\`\`rust
let temperature = 75.0;

if temperature > 90.0 {
    println!("Arrêt d'urgence");
} else if temperature > 70.0 {
    println!("Attention : température élevée");
} else if temperature > 30.0 {
    println!("Température supérieure à la normale");
} else {
    println!("Température normale");
}
\`\`\`

Commencer par les cas les plus prioritaires ou les plus restrictifs. Si le test \`temperature > 30.0\` était placé en premier, une température de 95 °C entrerait déjà dans cette branche et n'atteindrait jamais le test d'urgence.

## 3. Plusieurs if indépendants ou une seule chaîne ?

Plusieurs \`if\` indépendants peuvent tous s'exécuter :

\`\`\`rust
if temperature > 30.0 {
    println!("Au-dessus de 30");
}
if temperature > 70.0 {
    println!("Au-dessus de 70");
}
\`\`\`

Avec \`if / else if / else\`, une seule branche de la chaîne est choisie : la première dont la condition est vraie.

Choisir selon le besoin : plusieurs alertes simultanées possibles, ou un seul état final exclusif.

## 4. Combiner des critères

Les opérateurs booléens permettent de réunir plusieurs informations :

\`\`\`rust
let temperature = 95.0;
let pression = 7.5;
let moteur_actif = true;

if temperature > 90.0 || pression > 8.0 {
    println!("Arrêt d'urgence");
} else if moteur_actif && temperature > 70.0 {
    println!("Attention : température élevée");
} else {
    println!("Fonctionnement normal");
}
\`\`\`

- \`A && B\` : A ET B doivent être vrais.
- \`A || B\` : A OU B doit être vrai.
- \`!A\` : inverse A.

Les parenthèses peuvent clarifier les conditions composées.

## 5. Une condition peut produire une valeur

En Rust, \`if\` peut aussi être une expression. Cela signifie qu'elle peut produire une valeur affectée à une variable.

\`\`\`rust
let temperature = 75.0;

let etat_systeme = if temperature > 90.0 {
    "Arrêt d'urgence"
} else if temperature > 70.0 {
    "Attention"
} else {
    "Normal"
};

println!("État : {}", etat_systeme);
\`\`\`

Toutes les branches doivent produire des valeurs compatibles, ici des chaînes littérales. Ne pas confondre la valeur produite par le \`if\` avec l'affichage réalisé ensuite par \`println!\`.

## 6. Erreurs fréquentes
- Oublier que la condition doit être un booléen.
- Placer un cas général avant un cas prioritaire.
- Croire que \`else if\` fonctionne comme plusieurs \`if\` indépendants.
- Mélanger affichage et valeur retournée par l'expression conditionnelle.
- Produire des types différents dans les branches d'un \`if\` utilisé comme expression.

## 7. Avant les exercices
Le fichier d'énoncés séparé est \`../exercices/jour-004-exercices.md\`.

**Pause obligatoire :** as-tu des questions sur \`if\`, \`else if\`, \`else\`, l'ordre des conditions ou le fait qu'un \`if\` puisse produire une valeur ? Souhaites-tu un autre exemple avant les exercices ?
