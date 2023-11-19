# Framework frontend/backend
Nous avons choisi un Framework full stack nommé [SvelteKit](https://kit.svelte.dev).

## La communication entre le frontend et le backend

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