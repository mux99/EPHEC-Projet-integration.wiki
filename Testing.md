## Tests unitaires


**code coverage**:
Tout les éléments css global ont été testé et sont passés (100%)

## Tests d'intégration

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
</details>


## Tests physiques

## Bilan
(Qu'avez-vous réalisé comme tests ? Quand ? Comment ? De Quel type ? Que lest votre point de vue ? )

