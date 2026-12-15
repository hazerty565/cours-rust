# Jour 003 — Opérateurs et expressions

- **Phase :** 1 — Fondations
- **Prérequis :** Jour 002 — Variables et types
- **Durée :** 20 à 30 minutes
- **Environnement :** [Rust Playground](https://play.rust-lang.org/)

## Objectifs
Utiliser les opérateurs arithmétiques, comparer des valeurs, combiner des booléens et distinguer une expression d'une instruction.

## 1. Calculer avec des opérateurs

Les opérateurs arithmétiques usuels sont :

| Opérateur | Rôle | Exemple |
|---|---|---|
| \`+\` | addition | \`8 + 2\` donne \`10\` |
| \`-\` | soustraction | \`8 - 2\` donne \`6\` |
| \`*\` | multiplication | \`8 * 2\` donne \`16\` |
| \`/\` | division | \`8 / 2\` donne \`4\` |
| \`%\` | reste de division | \`8 % 3\` donne \`2\` |

Le type des opérandes compte. Une division entre entiers produit un entier : la partie décimale est supprimée. Pour obtenir un résultat décimal, utiliser des flottants.

\`\`\`rust
fn main() {
    let division_entiere = 17 / 5; // 3
    let division_reelle = 17.0 / 5.0; // 3.4
    let reste = 17 % 5; // 2

    println!("{} / {} ; reste {}", division_entiere, division_reelle, reste);
}
\`\`\`

## 2. Priorité des opérations

Comme en mathématiques, certaines opérations sont prioritaires. Les parenthèses rendent l'intention explicite.

\`\`\`rust
let a = 2 + 3 * 4;     // 14
let b = (2 + 3) * 4;   // 20
\`\`\`

Prendre l'habitude d'ajouter des parenthèses lorsque cela rend un calcul métier plus lisible.

## 3. Comparer des valeurs

Les opérateurs de comparaison produisent un booléen (\`true\` ou \`false\`) :

- \`==\` égal à ; \`!=\` différent de ;
- \`>\` supérieur à ; \`<\` inférieur à ;
- \`>=\` supérieur ou égal ; \`<=\` inférieur ou égal.

Attention : \`=\` affecte une valeur, tandis que \`==\` compare deux valeurs.

\`\`\`rust
let temperature = 32.0;
let surchauffe = temperature > 30.0; // true
\`\`\`

## 4. Combiner des conditions booléennes

- \`&&\` signifie ET : les deux conditions doivent être vraies.
- \`||\` signifie OU : au moins une condition doit être vraie.
- \`!\` inverse un booléen.

Exemple : une alarme doit être déclenchée si la température est trop élevée ET si le système est en fonctionnement.

\`\`\`rust
let temperature = 85.0;
let moteur_actif = true;
let alarme = temperature > 80.0 && moteur_actif;
let securite_inactive = !moteur_actif;
\`\`\`

## 5. Expression et instruction

Une expression calcule/produit une valeur. Une instruction réalise une action ou organise le programme. Cette différence deviendra importante avec les blocs, les conditions et les fonctions.

\`\`\`rust
let resultat = 10 + 5; // 10 + 5 est une expression qui produit 15
println!("{}", resultat); // appel de macro utilisé comme instruction
\`\`\`

Une comparaison telle que \`temperature > 30.0\` est également une expression : elle produit un booléen.

## 6. Erreurs fréquentes
- Confondre \`=\` et \`==\`.
- Oublier que la division entière tronque la partie décimale.
- Utiliser des types incompatibles dans une opération.
- Confondre \`&&\` (les deux) et \`||\` (au moins une).
- Écrire \`!condition == false\` alors que \`!condition\` suffit généralement.

## 7. Avant les exercices
Réfléchis à la différence entre calculer un résultat et tester une propriété de ce résultat. Les trois exercices sont dans le fichier séparé : \`../exercices/jour-003-exercices.md\`.

**Pause obligatoire :** as-tu des questions sur les opérateurs, les comparaisons, les booléens ou la différence entre expression et instruction ? Souhaites-tu un autre exemple avant les exercices ?
