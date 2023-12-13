## Tests unitaires

## Tests d'intégration
Nous avons décidé de moins nous concentrer sur les tests d'intégrations, car le framework que nous utilisons (*SvelteKit*) implémente une API de manière automatique via 2 méthodes de communications : 
- [Du Backend vers le Frontend](https://github.com/mux99/pocket-bot/wiki/Analyse-application-Web#du-backend-vers-le-frontend) : à l'aide des [fonctions load](https://kit.svelte.dev/docs/load). 

   Cette technique permet de passer des données du Backend vers le Frontend à l'aide de la valeur de retour d'une fonction exécutée en Backend lors du chargement de la page. La fonction étant exécutée en Backend, il est possible de faire des appels à la base de données et de passer le résultat à la valeur de retour de la fonction.

   Note : Il est aussi possible de faire un appel à l'API dans cette fonction load, mais ce serait une perte de temps et faire des étapes en plus. La fonction load appelant une route d'API, elle-même faisant une requête à la base de données. Et comme on l'a vu avant, il est possible de faire directement un appel à la base de données, sans passer par l'API.
- [Du Frontend vers Backend](https://github.com/mux99/pocket-bot/wiki/Analyse-application-Web#du-frontend-vers-le-backend) : à l'aide des [form actions](https://kit.svelte.dev/docs/form-actions).

   Cette technique permet de faire passer des données du Frontend vers le Backend à l'aide de formulaires. Lors de l'envoi d'un formulaire, le Backend permet de recevoir les données du formulaires et de les traiter à l'aide d'une fonction associée à une action, elle-même associée à un bouton d'envoi du formulaire. Il est même possible de renvoyer des valeurs de retours à cette fonction, ces données de retour seront reçues par le Frontend, ce qui permet de donner un retour à l'utilisateur.

Ces 2 techniques implémentent, à la manière d'une boîte noire, par elles-mêmes une API. Il est donc très compliqué de faire des tests d'intégrations sur la partie Frontend ou Backend.

## Tests End 2 End

Pour les tests End 2 End, nous avons décidé d'utiliser la librairie PlayWright.
Liste des tests :
<details>
<summary>Footer</summary>

**Commit** : [feat(layout): add footer](https://github.com/mux99/pocket-bot/commit/cb02ceef7ea349558de9c9caafd6ef07323672c3)

**Objectif** : Les tests ont pour but de montrer que pour un utilisateur connecté, le footer mène bien aux différentes pages les plus utilisées. Ainsi que lorsqu'une des pages est visitées, l'un des liens (*celui qui mène vers la page actuelle*) soit d'une couleur à ce que l'utilisateur sache qu'il est sur la page du bouton.

**Utilité du tests** : si un jour l'une des pages changent de route où qu'il ne suffit plus d'être connecté.
</details>

<details>
<summary>CSS global</summary>

**Commit**:
[feature(layout): global css + tests](https://github.com/mux99/pocket-bot/pull/64/commits/f5ab37299acbf0ee650ab927662af27e4d7b913b)

**Objectif**:
Le test ajouté a pour objectif de vérifier la conformité des propriétés CSS spécifiées dans le fichier app.css de l'application. 
cible les éléments clés de la page: titres, les boutons, les formulaires, etc.

**Utilité du Test** : 
Ils permettent une détection des erreurs de style, ce qui assure une interface correcte. Permettent de s'assurer que les élements css sont présent sur la page même si ils peuvent être vérifié depuis la page web (suretée).

**code coverage**:
Tout les éléments css global ont été testé et sont passés (100%)
</details>


## Tests physiques

## Bilan
(Qu'avez-vous réalisé comme tests ? Quand ? Comment ? De Quel type ? Que lest votre point de vue ? )

