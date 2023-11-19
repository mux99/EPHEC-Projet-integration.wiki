# Framework frontend/backend
Nous avons choisi un Framework full stack nommé [SvelteKit](https://kit.svelte.dev), c'est un Framework JavaScript basé sur [Svelte](https://svelte.dev) et [Vite](https://vitejs.dev).

## La communication entre le frontend et le backend :
Étant un Framework full stack, SvelteKit nous donne le choix de faire une API ou non. Si on ne souhaite pas en faire une, le Framework nous propose plusieurs moyen de faire communiquer le backend avec le frontend (*et inversément*).
Voici les 2 exemples qu'on utilise le plus dans notre application :

### Du backend vers le frontend
Il est possible de déclarer, dans le JavaScript côté client, une variable nommé `data` qui sera initialisé au chargement de la page, grâce à une fonction backend qui retournera sa valeur. Il est alors possible, de par exemple, aller chercher les informations de l'utilisateurs dans la base de données et de les contenir dans cette variable `data`.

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