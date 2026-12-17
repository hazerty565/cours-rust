# Pistes de projets et découverte de l'écosystème Rust

Ce document conserve quelques idées évoquées pendant le parcours. Ce sont des **pistes pour plus tard**, pas des objectifs à commencer maintenant ni un changement de l'ordre des cours. Elles seront reprises lorsque les bases nécessaires seront acquises.

## Exemple fil rouge : un générateur de mots mêlés

Un même programme pourrait évoluer à travers plusieurs interfaces, sans réécrire toute sa logique :

1. **Version terminal** : afficher et manipuler la grille dans le terminal, par exemple avec [Ratatui](https://ratatui.rs/).
2. **Version graphique native** : proposer ensuite une interface de bureau en Rust, par exemple avec [egui](https://www.egui.rs/).
3. **Version desktop avec Tauri** : conserver le moteur en Rust et développer l'interface en technologies web (par exemple Svelte, HTML, CSS et TypeScript). Dans cette architecture, la partie UI n'est donc pas écrite en Rust.

L'idée importante est de distinguer :
- le **moteur** : dictionnaire, filtrage des mots, génération et validation de la grille ;
- l'**interface** : affichage, navigation, saisie et interactions avec l'utilisateur.

À terme, le moteur pourrait être isolé dans une crate Rust réutilisable par plusieurs interfaces. Cette organisation pourra être étudiée lorsque les notions de modules, crates, Cargo et architecture de projet auront été abordées.

## Apprendre à choisir les crates

Le parcours devra aussi apprendre progressivement à trouver et sélectionner les bibliothèques adaptées à un besoin concret, plutôt que de choisir une crate au hasard ou d'en ajouter systématiquement une.

Exemples de besoins à explorer plus tard :
- détecter les caractéristiques d'une machine (processeur, mémoire, etc.) ;
- lire, créer et manipuler des fichiers et des chemins ;
- construire une interface terminal ou graphique ;
- sérialiser et désérialiser des données.

Pour chaque besoin, la démarche sera :
1. préciser ce que le programme doit faire ;
2. vérifier si la bibliothèque standard de Rust suffit ;
3. rechercher plusieurs crates candidates si nécessaire ;
4. lire leur documentation et examiner leurs API ;
5. comparer leur maintenance, leurs fonctionnalités, leur compatibilité, leurs dépendances et leur licence ;
6. tester une solution dans un petit programme ;
7. expliquer et justifier le choix retenu.

La découverte de crates comme `ratatui` pourra aussi servir à comprendre qu'un projet peut être réparti en plusieurs crates spécialisées (par exemple composants, macros ou backends de terminal). Il ne sera pas nécessaire de connaître cette organisation en détail au début : on commencera par utiliser une bibliothèque adaptée à un besoin simple, puis on apprendra à lire sa documentation.

## Principe pédagogique

Ces sujets seront introduits au bon moment, avec des exemples guidés et une autonomie croissante. L'objectif est de savoir **chercher, comprendre, choisir et utiliser** les outils de l'écosystème Rust. On ne commencera pas ces projets avancés avant d'avoir acquis les prérequis du langage et du raisonnement algorithmique.
