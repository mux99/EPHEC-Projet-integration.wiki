# Framework frontend/backend
Nous avons choisi un Framework full stack nommé [SvelteKit](https://kit.svelte.dev), c'est un Framework JavaScript basé sur [Svelte](https://svelte.dev) et [Vite](https://vitejs.dev).

## La communication entre le frontend et le backend :
Étant un Framework full stack, SvelteKit nous donne le choix de faire une API ou non. Si on ne souhaite pas en faire une, le Framework nous propose plusieurs moyen de faire communiquer le backend avec le frontend (*et inversément*).
Voici les 2 exemples qu'on utilise le plus dans notre application :

- ### Du backend vers le frontend
   Il est possible de déclarer, dans le JavaScript côté client, une variable nommé `data` qui sera initialisé au chargement de la page, grâce à une fonction backend qui retournera sa valeur. Il est alors possible, de par exemple, aller chercher les informations de l'utilisateurs dans la base de données et de les contenir dans cette variable `data`.

- ### Du frontend vers le backend
   Une manière simple d'envoyer des données aux serveurs est via les "*Forms actions*". SvelteKit donne des outils très simples d'utilisations pour implémenter l'envoi des données d'un formulaire. En faisant une liste de clés valeurs pour le formulaire, la clé représentant l'action et la valeur l'action a effectué. L'action a effectué est une fonction, ce qui nous permet de renvoyer une valeur de retour qui pourra sera récupérée par le frontend et afficher pour le client.

## Un routage simple et lisible
Le routage avec SvelteKit et très simple, car il est défini par l'architecture de dossiers se trouvant dans le répertoire `src/routes`. Chaque répertoire représentera une route.
Si on prend par exemple l'architecture suivante :
```
routes/
├─ profile/
│  ├─ modify/
├─ register/
├─ login/
├─ parts/
│  ├─ [partId]/
```
On aura les routes suivantes :
- `/profile`
- `/profile/modify`
- `/register`
- `/login`
- `/parts`
`/parts/<partId` qui est une route paramétrée

## Le choix de la charge de travail :
Avec SvelteKit, il est possible de choisir si c'est le serveur ou le client qui effectue les calculs. Et ce de manière très simple, encore une fois tout est défini par l'architecture des fichiers, mais cette fois-ci plus particulièrement leur nom.
Dans un dossier qui représente une route, il est possible de créer plusieurs fichiers JavaScript qui seront reconnus d'une certaine manière par le Framework :
- `+page.js` : le code sera exécuté par le client
- `+page.server.js` : le code sera exécuté par le serveur

***

# Choix du SGBD :

# ORM ou pas ?