## Tests unitaires
Pour les tests unitaires, nous utilisons la librairie [Vitest](https://vitest.dev/), car très simple d'utilisons et permet de faire des test unitaires très rapidement.

### Liste des tests :
<details>
<summary>Fichier account.js</summary>

**Commit** : [test(account): add account's unit tests](https://github.com/mux99/pocket-bot/commit/464399f7c510de89519bcdf35d28976584ace4ad)

**Objectif** : Tester toutes les fonctions avec tous les cas possibles du fichier [`account.js`](https://github.com/mux99/pocket-bot/blob/main/services/web/svelte-kit/src/lib/server/account.js)

**Coverage** : 81%
<br>
Le coverage de 81% s'explique, car il est difficile d'utiliser certaine fonction hors contexte. Par exemple, la fonction `setSession` n'a pas pu être testée en raison du fait qu'elle demande un objet `cookie` qui ne peut être instanciée dans un environnement de test (*différent du `document.cookie` qui est un string*).
</details>

## Tests d'intégration
Nous avons décidé de ne pas implémenter de tests d'intégrations, car le framework que nous utilisons (*SvelteKit*) implémente une API de manière automatique via 2 méthodes de communications : 
- [Du Backend vers le Frontend](https://github.com/mux99/pocket-bot/wiki/Analyse-application-Web#du-backend-vers-le-frontend) : à l'aide des [fonctions load](https://kit.svelte.dev/docs/load). 

   Cette technique permet de passer des données du Backend vers le Frontend à l'aide de la valeur de retour d'une fonction exécutée en Backend lors du chargement de la page. La fonction étant exécutée en Backend, il est possible de faire des appels à la base de données et de passer le résultat à la valeur de retour de la fonction.

   Note : Il est aussi possible de faire un appel à l'API dans cette fonction load, mais ce serait une perte de temps et faire des étapes en plus. La fonction load appelant une route d'API, elle-même faisant une requête à la base de données. Et comme on l'a vu avant, il est possible de faire directement un appel à la base de données, sans passer par l'API.
- [Du Frontend vers Backend](https://github.com/mux99/pocket-bot/wiki/Analyse-application-Web#du-frontend-vers-le-backend) : à l'aide des [form actions](https://kit.svelte.dev/docs/form-actions).

   Cette technique permet de faire passer des données du Frontend vers le Backend à l'aide de formulaires. Lors de l'envoi d'un formulaire, le Backend permet de recevoir les données du formulaires et de les traiter à l'aide d'une fonction associée à une action, elle-même associée à un bouton d'envoi du formulaire. Il est même possible de renvoyer des valeurs de retours à cette fonction, ces données de retour seront reçues par le Frontend, ce qui permet de donner un retour à l'utilisateur.

Ces 2 techniques implémentent, à la manière d'une boîte noire, par elles-mêmes une API. Il est donc très compliqué de faire des tests d'intégrations sur la partie Frontend ou Backend.

## Tests End 2 End

Pour les tests End 2 End, nous avons décidé d'utiliser la librairie PlayWright.

### Liste des tests :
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
Pour les tests physiques nous avons décidés de faire des tests de résistances physiques.

Lien vers l'expliquation des tests: [epliquation des tests](https://github.com/mux99/pocket-bot/wiki/US_Jonas_Gendebien)

Objectif: vérifier que les pièces du robot peuvent supporter le stress du poids qui leur est infligé, en particulier pour les bras et les servomoteurs, avec une charge maximale de 1 kg.

<details>
<summary>Bras</summary>

Pour évaluer la solidité des bras qui ont été fait pour supporter 1 kg, des simulations dans Fusion 360 ont été réalisées. L'application d'une force de 4 kg a été testée, un nombre de chance de rupture sur une échelle de 0 (cassé) à 8 (très robuste) a été mis en avant par fusion. Les résultats ont confirmé une vraiment bonne résistance, évaluée à un niveau très élevé (8), ce qui du coup assure une fiabilité pour l'impression.

Dans fusion 360, les matériaux utilisés ont été définis, et les zones réactives aux forces ont été identifiées. Ces détails ont permis d'assurer une résistance optimale dans les zones clés. Les supports des servomoteurs, prévus pour une charge de 4 kg ont subi des analyses de résistance réussies.

</details>

<details>
<summary>support de cervo</summary>

Les mêmes tests ont été réussi aussi pour les servo.

</details>


