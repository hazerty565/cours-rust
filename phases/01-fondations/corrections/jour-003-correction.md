# Jour 003 — Correction et bilan

Cette correction synthétise les résultats et points de compréhension consignés dans le journal de séance. Les exemples ci-dessous sont des solutions de référence ; ils ne prétendent pas reproduire mot pour mot le code initial de l'apprenant.

## Exercice 1 — Calculatrice

\`\`\`rust
fn main() {
    let a = 17;
    let b = 5;

    println!("Addition : {}", a + b);
    println!("Soustraction : {}", a - b);
    println!("Multiplication : {}", a * b);
    println!("Division entière : {}", a / b);
    println!("Reste : {}", a % b);
}
\`\`\`

Résultats : 22, 12, 85, 3 et 2. La division entière ne conserve pas la partie décimale. L'apprenant a correctement expliqué ce comportement.

## Exercice 2 — Comparaisons et booléens

\`\`\`rust
fn main() {
    let temperature = 35.0;
    let moteur_actif = true;

    let temperature_elevee = temperature > 30.0;
    let alarme = moteur_actif && temperature_elevee;
    let moteur_inactif = !moteur_actif;

    println!("Température élevée : {}", temperature_elevee);
    println!("Alarme : {}", alarme);
    println!("Moteur inactif : {}", moteur_inactif);
}
\`\`\`

Rappel : \`&&\` est ET, \`||\` est OU, \`!\` inverse un booléen. La différence entre ET et OU a été expliquée correctement pendant la séance. Des erreurs de syntaxe ponctuelles dans l'expression de négation et l'affectation ont été corrigées au fil de l'accompagnement.

## Exercice 3 — Calcul du prix

\`\`\`rust
fn main() {
    let prix = 50.0;
    let taux_reduction = 0.10;
    let reduction = prix * taux_reduction;
    let prix_final = prix - reduction;
    let depasse_quarante = prix_final > 40.0;

    println!("Prix initial : {}", prix);
    println!("Réduction : {}", reduction);
    println!("Prix final : {}", prix_final);
    println!("Dépasse 40 : {}", depasse_quarante);
}
\`\`\`

Résultats attendus : 50.0, 5.0, 45.0 et \`true\`. L'apprenant a correctement distingué l'opérateur de comparaison \`>\` de l'opérateur de soustraction \`-\`.

## Bilan consigné
- Exercice 1 : validé.
- Exercice 2 : validé après corrections syntaxiques guidées.
- Exercice 3 : validé après revue et amélioration de présentation.
- **Jour 003 : validé.**

Point à consolider : priorités opératoires et distinction entre expressions et instructions.
