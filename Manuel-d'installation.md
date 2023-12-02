# créer svelte

Tout ce dont vous avez besoin pour construire un projet Svelte, alimenté par [`create-svelte`](https://github.com/sveltejs/kit/tree/master/packages/create-svelte).

## Creating a project

Si vous lisez ceci, vous avez probablement déjà accompli cette étape. Félicitations !

```bash
# créer un nouveau projet dans le répertoire courant
npm create svelte@latest

# create a new project in my-app
npm create svelte@latest my-app
```

## Développement

Une fois que vous avez créé un projet et installé les dépendances avec npm install (ou pnpm install ou yarn), lancez un serveur de développement :

```bash
npm run dev

# ou démarrez le serveur et ouvrez l'application dans un nouvel onglet du navigateur
npm run dev -- --open
```

## Building

Pour créer une version de production de votre application :

```bash
npm run build
```
Vous pouvez prévisualiser la version de production avec npm run preview.

> Pour déployer votre application, vous devrez peut-être installer un [adaptateur](https://kit.svelte.dev/docs/adapters) pour votre environnement cible.
