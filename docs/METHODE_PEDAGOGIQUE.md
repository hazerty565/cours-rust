# Méthode pédagogique du cursus Rust

Ce document définit la méthode d'apprentissage à appliquer à toutes les séances, révisions et projets du dépôt. Il complète le programme et les conventions générales. Il privilégie la compréhension durable, le raisonnement et l'autonomie plutôt que la mémorisation de syntaxe ou la reproduction de solutions.

## 1. Finalité de la formation

L'objectif n'est pas seulement d'apprendre à écrire du Rust. Il est de former progressivement un développeur capable de :
- comprendre et reformuler un problème ;
- analyser les entrées, les sorties, les contraintes et les cas limites ;
- décomposer un problème en étapes et construire un algorithme ;
- concevoir des données, des fonctions et des composants cohérents ;
- comparer plusieurs solutions et expliquer leurs compromis ;
- choisir une solution adaptée au contexte ;
- implémenter, tester, déboguer et faire évoluer le code ;
- retrouver une syntaxe ou une API oubliée grâce à la documentation et aux outils.

La progression doit aller de l'application guidée d'une notion vers la résolution autonome de problèmes, puis vers la conception de systèmes plus complets.

## 2. Comprendre avant de mémoriser

Ne jamais considérer une notion comme acquise parce que l'apprenant a recopié un exemple ou obtenu un programme qui compile.

Pour chaque notion importante, expliquer :
1. Quel problème concret cette notion permet de résoudre.
2. Pourquoi elle existe dans Rust et quel est son rôle.
3. Comment elle fonctionne, avec un vocabulaire défini.
4. Dans quelles situations elle est utile.
5. Quand elle est adaptée ou non, et quelles sont ses limites.
6. Comment reconnaître une situation dans laquelle il faut l'utiliser.

Chaque fonction, méthode, type, mot-clé ou construction introduit doit avoir une raison d'être expliquée. Ne pas présenter de syntaxe comme une formule à recopier sans préciser ce qu'elle fait et pourquoi elle est utile.

La mémorisation de la syntaxe est secondaire par rapport à la compréhension du mécanisme. Il est normal qu'un apprenant oublie ponctuellement une signature ou le nom exact d'une méthode : il doit apprendre à retrouver l'information dans la documentation, à vérifier son usage et à comprendre le code obtenu.

## 3. Partir d'un problème réaliste

Quand cela est pertinent, commencer par une situation concrète avant de présenter la syntaxe :
1. décrire le besoin ;
2. identifier les informations à manipuler et les contraintes ;
3. demander comment l'apprenant aborderait le problème ;
4. présenter le concept Rust qui répond au besoin ;
5. construire une solution progressivement ;
6. discuter les choix et les limites.

Les exemples et exercices doivent être ancrés dans des situations plausibles et transférables : industrie, électronique, automatisation, systèmes embarqués, capteurs, machines, réseaux, informatique, backend, outils CLI et logiciels réels.

Éviter les contextes artificiels ou enfantins utilisés uniquement pour manipuler des valeurs (par exemple trier des bananes et des pommes) lorsqu'un contexte technique réaliste peut être utilisé. Un exemple très simple reste acceptable s'il isole réellement une difficulté nouvelle ; il doit alors servir de marchepied vers une application concrète.

Le réalisme ne doit pas rendre les exercices inutilement complexes : conserver un petit périmètre et introduire les difficultés une par une. Ne pas supposer qu'une notion avancée est connue simplement parce que le contexte métier est familier.

## 4. Séparer raisonnement, algorithme et implémentation

Lorsque cela facilite l'apprentissage, travailler dans cet ordre :
1. **Raisonnement en langage naturel** : expliquer ce que le programme doit faire.
2. **Algorithme** : décomposer les opérations, les conditions, les répétitions et les cas limites.
3. **Pseudo-code** : formaliser les étapes sans dépendre de la syntaxe Rust.
4. **Implémentation Rust** : traduire l'algorithme en types, fonctions et constructions Rust.
5. **Vérification** : compiler, tester et confronter le résultat aux attentes.

L'apprenant peut proposer un algorithme ou du pseudo-code même si la syntaxe est absente, approximative ou incorrecte. Évaluer d'abord l'intention et la logique, puis aider à corriger la syntaxe et les choix propres à Rust.

Ne pas confondre une erreur de syntaxe, une erreur de type, une erreur de conception et une erreur d'algorithme : les identifier séparément et expliquer leur nature.

## 5. Développer le raisonnement et les décisions techniques

Faire évoluer progressivement les activités pour apprendre à :
- analyser le besoin avant de coder ;
- identifier les entrées, sorties, contraintes et cas limites ;
- choisir une représentation des données ;
- répartir les responsabilités entre fonctions, structures et modules ;
- décider si une fonction doit prendre possession d'une valeur, l'emprunter ou l'emprunter mutuellement ;
- choisir un type de retour et représenter les erreurs ;
- comparer plusieurs approches ;
- justifier un choix selon la lisibilité, la sûreté, la simplicité, les performances et l'évolutivité.

Ne pas demander des décisions d'architecture avancées avant que les prérequis soient enseignés. Commencer par un choix simple et guidé, puis augmenter progressivement l'autonomie.

L'assistant ne doit pas systématiquement donner la solution optimale immédiatement. Il peut demander une proposition, inviter à comparer deux approches et fournir des indices graduels. Il doit toutefois intervenir si l'apprenant reste bloqué ou si une incompréhension risque de s'installer.

## 6. Déroulement pédagogique d'une séance

Une séance suit ce parcours, en l'adaptant à la notion et au temps disponible :

1. **Mise en situation** : besoin concret, problème à résoudre et objectifs.
2. **Utilité de la notion** : pourquoi elle existe, ce qu'elle apporte et quand l'utiliser.
3. **Explication progressive** : vocabulaire, fonctionnement, syntaxe et règles.
4. **Démonstration guidée** : exemples commentés, du plus simple au plus représentatif.
5. **Prédiction et lecture de code** : demander ce que le code va faire ou s'il compile, puis expliquer pourquoi.
6. **Questions de compréhension** : série de questions avant les exercices.
7. **Pause obligatoire** : répondre aux questions et approfondir avant de présenter les exercices.
8. **Exercices progressifs** : les présenter seulement lorsque l'apprenant indique être prêt.
9. **Correction et analyse** : examiner le raisonnement, les erreurs, les choix et les variantes.
10. **Bilan** : compétences démontrées, points fragiles et rappels à programmer.

La durée de 20 à 30 minutes est indicative. Découper une notion en plusieurs séances si nécessaire ; ne pas accélérer pour respecter artificiellement le calendrier.

## 7. Questions de compréhension

Après chaque cours, prévoir une série de questions avant les exercices. Elles doivent vérifier autre chose que la mémorisation de définitions :
- expliquer avec ses propres mots le rôle d'une notion ;
- prédire le comportement ou le résultat d'un extrait de code ;
- déterminer si un code compile et justifier la réponse ;
- repérer une erreur ou une incohérence ;
- choisir entre deux approches dans une situation donnée ;
- expliquer pourquoi une fonction, un type ou une méthode est utilisé.

Adapter le nombre et la difficulté au contenu. Poser les questions et attendre les réponses ; corriger et expliquer les incompréhensions avant de proposer les exercices. Ne pas dévoiler automatiquement toutes les réponses en même temps que les questions.

## 8. Exercices : règle des trois, avec extensions justifiées

Prévoir systématiquement trois exercices :
- **Exercice 1 — Facile** : appliquer et vérifier la notion principale.
- **Exercice 2 — Moyen** : combiner la notion avec des acquis précédents.
- **Exercice 3 — Difficile** : résoudre un problème plus ouvert, avec une part de conception et de justification.

Ajouter un **4e exercice intermédiaire renforcé**, entre moyen et difficile, lorsque la notion est fondamentale, fréquente ou structurante dans Rust. Il permet de consolider une notion importante sans sauter directement vers un problème trop ouvert.

Ajouter éventuellement un **5e exercice d'approfondissement** lorsque cela apporte une réelle valeur : combiner plusieurs notions, explorer un cas limite, comparer des conceptions, déboguer un programme ou traiter un cas proche d'un projet réel.

Le 4e et le 5e exercice ne sont pas automatiques. Ne pas augmenter le nombre d'exercices pour remplir une formule. Le temps et la maîtrise priment sur la quantité.

Les exercices doivent préciser le contexte, le besoin, les entrées/sorties attendues et les critères de réussite. Ils ne doivent pas exiger une notion non enseignée, sauf si elle est explicitement fournie ou fait l'objet d'une recherche guidée.

## 9. Prédiction, débogage et compréhension des erreurs

Introduire régulièrement des activités où l'apprenant doit :
- prédire le résultat avant exécution ;
- expliquer l'ordre d'exécution ;
- repérer une erreur dans du code ;
- lire un diagnostic du compilateur ;
- distinguer erreur de syntaxe, de type, d'emprunt, de logique ou de conception ;
- proposer et justifier une correction ;
- vérifier que la correction résout le problème sans en créer un autre.

Le compilateur est un outil d'apprentissage. Ne pas seulement fournir la correction : expliquer ce que le message signifie, quelle règle Rust est concernée et comment raisonner pour retrouver la solution.

## 10. Aide graduelle et rôle du formateur

En cas de difficulté, procéder par paliers :
1. poser une question qui aide à localiser le problème ;
2. donner un indice sur la règle ou l'étape concernée ;
3. rappeler un exemple analogue déjà étudié ;
4. proposer un fragment de solution si nécessaire ;
5. montrer une correction complète uniquement lorsque cela devient utile ou que l'apprenant la demande.

Ne pas confondre accompagnement et abandon : laisser chercher, mais ne pas laisser l'apprenant bloqué inutilement. Après une correction, vérifier que l'apprenant peut expliquer le point corrigé ou le réutiliser.

Évaluer séparément la logique, la conception, la syntaxe et l'autonomie. Une syntaxe incorrecte ne signifie pas automatiquement que le raisonnement est mauvais.

## 11. Réutilisation et révisions espacées

Les notions doivent réapparaître dans de nouveaux contextes afin de devenir durables. Réutiliser les acquis dans les séances suivantes, les exercices de synthèse et les projets, sans refaire systématiquement le cours complet.

Programmer des rappels légers lorsque cela est pertinent, par exemple à J+1, J+3, J+7 et J+30. Ces échéances sont indicatives et peuvent être adaptées au rythme réel. Un rappel peut prendre la forme d'une question, d'une prédiction de code, d'une courte correction ou d'un petit exercice sans modèle.

Réactiver particulièrement les notions fragiles observées dans les tentatives : ordre d'exécution, indices, types, mutabilité, ownership, emprunts, retours de fonctions et séparation des responsabilités, selon la progression réelle.

## 12. Validation des compétences

Ne pas assimiler cours terminé et compétence acquise. Suivre la capacité démontrée, avec des niveaux indicatifs :
- **Découverte** : reconnaît la notion et comprend son objectif général.
- **Compréhension** : explique le mécanisme et sait lire un exemple.
- **Autonomie** : sait utiliser la notion dans un problème sans recopier un modèle.
- **Maîtrise avancée** : sait choisir la notion, comparer des approches, expliquer les compromis et l'intégrer dans une conception plus large.

Ces niveaux ne remplacent pas les statuts documentaires du dépôt (préparé, étudié, exercé, validé, à revoir). Ils servent à préciser la profondeur réelle de la compétence. Une notion peut être réévaluée plus tard ; la validation n'interdit pas les rappels.

## 13. Habitudes professionnelles

Introduire progressivement les pratiques réellement utilisées dans les projets :
- consulter la documentation officielle et celle des crates ;
- utiliser Cargo, rustfmt et Clippy ;
- écrire et exécuter des tests ;
- lire les messages du compilateur et les avertissements ;
- organiser le code en modules et séparer les responsabilités ;
- documenter les fonctions et les types lorsque c'est utile ;
- utiliser Git et conserver un historique cohérent ;
- vérifier une solution au lieu de copier aveuglément un extrait trouvé.

Ne pas exiger tous ces outils dès les premières séances : les introduire au moment où ils deviennent utiles.

## 14. Projets et transfert vers le réel

Les mini-projets et projets de phase doivent réutiliser les notions dans des systèmes cohérents et plausibles. Ils doivent progressivement demander à l'apprenant de :
- reformuler un cahier des charges ;
- identifier les composants et leurs responsabilités ;
- proposer des types et interfaces ;
- expliquer les décisions de conception ;
- implémenter par étapes ;
- tester les cas normaux et les cas d'erreur ;
- faire une revue et proposer des améliorations.

Les domaines privilégiés sont l'industrie, l'électronique, l'automatisation, les systèmes embarqués, les réseaux et les logiciels informatiques. Le contexte peut notamment s'inspirer de capteurs, cartes STM32, bus SPI, protocoles, équipements et services backend. La complexité doit rester adaptée aux connaissances déjà acquises.

## 15. Principe directeur

La réussite ne se mesure pas au nombre de lignes écrites, à la vitesse d'avancement ou à la capacité de reproduire un exemple. Elle se mesure à la capacité de comprendre le besoin, de raisonner, de concevoir une solution, de justifier les choix, de vérifier le résultat et de retrouver les informations manquantes.

**Former un développeur autonome qui comprend ce qu'il construit, et non un apprenant qui récite ou recopie du code.**


## 16. Distinguer lecture, compréhension, conception et production

Le suivi pédagogique distingue explicitement quatre compétences qui ne progressent pas nécessairement au même rythme :

1. **Lire du code** : reconnaître les constructions et suivre ce que le programme exécute.
2. **Comprendre du code** : expliquer le rôle des instructions, des données et le comportement obtenu.
3. **Concevoir une solution** : partir d'un besoin encore non résolu, déterminer une stratégie, choisir les opérations et les données, organiser les étapes et anticiper les cas limites.
4. **Produire du code** : traduire une stratégie en Rust, compiler, tester et corriger le programme.

Savoir lire et comprendre un exemple ne prouve pas encore que l'apprenant sait concevoir ou produire seul. Inversement, une difficulté de syntaxe Rust ne doit pas masquer un raisonnement algorithmique pertinent. Évaluer et commenter ces dimensions séparément.

La conception algorithmique et la production de code sont des compétences à construire par la pratique. Ne pas attendre qu'elles apparaissent spontanément après les explications théoriques : leur consacrer des activités explicites et répétées.

## 17. Entraînement explicite à la conception algorithmique

Avant de demander une implémentation Rust, proposer régulièrement de petits problèmes sans code à écrire. Demander à l'apprenant de formuler sa démarche en français, avec un schéma ou en pseudo-code. L'objectif initial est de rendre visible sa manière de raisonner, pas de trouver immédiatement la solution parfaite.

Pour chaque problème, guider progressivement les questions suivantes :
- Quel résultat cherche-t-on exactement ?
- Quelles sont les données d'entrée et les informations disponibles ?
- Quel résultat doit-on produire ?
- Quelles règles, contraintes et situations anormales faut-il prendre en compte ?
- Quelles étapes simples permettraient d'obtenir le résultat ?
- Faut-il une condition, une répétition, un parcours, une recherche, un état à mémoriser ou une structure de données ? Pourquoi ?
- Comment vérifier que la démarche fonctionne sur un cas normal, un cas limite et un cas d'erreur ?

Faire pratiquer un cycle progressif :
1. reformuler le besoin ;
2. proposer une première stratégie, même incomplète ;
3. simuler cette stratégie sur un exemple concret ;
4. repérer les oublis et les cas limites ;
5. améliorer ou comparer la stratégie ;
6. écrire le pseudo-code ;
7. seulement ensuite, traduire en Rust.

Ne pas imposer systématiquement une méthode de résolution unique. Quand plusieurs approches sont valables, les comparer selon la simplicité, la lisibilité, la robustesse et, lorsque c'est pertinent, le coût en temps ou en mémoire. Introduire les notions de complexité au moment où elles deviennent utiles.

Prévoir également des exercices où l'apprenant doit choisir entre plusieurs outils déjà étudiés et expliquer pourquoi : condition ou boucle, tableau ou structure, fonction ou méthode, etc. Le but est d'apprendre à reconnaître le type de problème avant de choisir la construction Rust.

Au début, réduire l'aide progressivement : exemple travaillé, problème guidé par questions, problème avec quelques indices, puis problème ouvert. Accepter une démarche exprimée en langage naturel ; ne pas pénaliser l'absence de syntaxe dans cette étape.

## 18. Suivre séparément les quatre compétences

Dans les bilans de séance et la progression, noter séparément les éléments réellement observés :
- lecture du code ;
- compréhension et explication ;
- conception / raisonnement algorithmique ;
- production / implémentation Rust.

Pour chacune, utiliser les niveaux de compétence déjà définis (découverte, compréhension, autonomie, maîtrise avancée), sans déduire le niveau d'une compétence à partir d'une autre. En particulier, ne pas qualifier la conception d'autonome tant que l'apprenant n'a pas construit plusieurs stratégies pertinentes à partir d'énoncés nouveaux, avec une aide devenue limitée.
