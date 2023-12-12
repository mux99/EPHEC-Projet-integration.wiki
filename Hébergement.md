## Choix de l'hébergement

Pour le projet PocketBot, des services d'hébergement potentiels tels que Google Cloud, AWS ou Azure pourraient être appropriés. Ces plateformes offrent la flexibilité pour une installation manuelle sur des machines virtuelles et présentent des structures tarifaires raisonnables basées sur le trafic de données.

Cependant, en tenant compte du statut du client, notre approche initiale penche vers une voie plus simplifiée. Plutôt que d'opter pour les services cloud conventionnels, la stratégie de déploiement repose sur l'utilisation de Docker car le client ne souhaite pas héberger cela en ligne très longtemps. Bien que ce choix puisse limiter la scalabilité, il se révèle rentable et adaptable pour peaufiner l'application dans des scénarios du monde réel.

En regardant vers l'avenir, les trois principaux fournisseurs de services cloud - Google Cloud, AWS et Azure - restent des candidats solides pour un déploiement ultérieur. Ces services fournissent des fonctionnalités de sécurité essentielles et des fonctionnalités de sauvegarde, même si obtenir des informations précises sur les tarifs peut représenter un défi.

## prérequis
**Compte Digital Ocean** :
Assurez-vous d'avoir un compte Digital Ocean. Si ce n'est pas le cas, vous devrez en créer un.

**Installation de Docker** :
Avant de commencer, installez Docker sur votre machine locale. Vous pouvez le faire en suivant les instructions sur le site officiel de Docker.

**Fichier Docker Compose** :
Préparez les fichiers Docker Compose nécessaires pour décrire vos services, notamment le conteneur de votre application web et le conteneur de la base de données. voir ci-dessous.

## Installation

### Configuration des Fichiers :
docker-compose.yml :
Ce fichier décrit les services nécessaires. Il y'a deux services : PostgreSQL et Svelte Kit.
PostgreSQL est utilisé pour la base de données, tandis que Svelte Kit est l'application web.
Assurez-vous que les ports exposés et les variables d'environnement sont configurés.

Voici le fichier ```docker-compose.yml``` que nous avons configuré:

```yml
version: "3"
services:
  postgres:
    build:
      context: ./services/database
      dockerfile: Dockerfile
    restart: always
    container_name: postgres

  svelte-kit:
    build:
      context: ./services/web
      dockerfile: Dockerfile
    container_name: svelte-kit
    ports:
      - "80:4173"
    depends_on:
      - postgres
    volumes:
      - web-logs:/root/.npm/

volumes:
  database-data:
  web-logs:
```

**/services/database/Dockerfile** :
Ici on spécifie comment construire l'image du conteneur PostgreSQL et définissons les variables d'environnement pour le mot de passe, l'utilisateur, et la base de données.
Copie le fichier scripts/schema.sql pour initialiser la base de données.

```Dockerfile
FROM postgres:latest

ENV POSTGRES_PASSWORD=2jP0iPXZcAsRRP2IP8zfTYW1U
ENV POSTGRES_USER=pocketuser
ENV POSTGRES_DB=pocketbot

EXPOSE 5432

COPY scripts/schema.sql /docker-entrypoint-initdb.d/

```

**/services/database/scripts/schema.sql** :
Ce fichier contient les scripts SQL pour créer la structure de la base de données:
```sql
/*
you can execute this script with this commmand: 
psql -U <username> -d <database> -f <file>
 */

CREATE TABLE IF NOT EXISTS users (
  user_id SERIAL PRIMARY KEY,
  username VARCHAR(50) UNIQUE NOT NULL,
  password VARCHAR(255) NOT NULL,
  deleted BOOLEAN NOT NULL DEFAULT FALSE
);

CREATE TABLE IF NOT EXISTS roles (
  role_id SERIAL PRIMARY KEY,
  name VARCHAR(50) NOT NULL
);

CREATE TABLE IF NOT EXISTS users_roles (
  user_id INT NOT NULL,
  role_id INT NOT NULL,
  CONSTRAINT pk_users_roles PRIMARY KEY (user_id, role_id),
  FOREIGN KEY (user_id) REFERENCES users(user_id) ON DELETE CASCADE,
  FOREIGN KEY (role_id) REFERENCES roles(role_id) ON DELETE CASCADE
);

CREATE TABLE IF NOT EXISTS sessions (
  session_id SERIAL PRIMARY KEY,
  user_id INT NOT NULL,
  uuid VARCHAR(255) UNIQUE NOT NULL,
  expires_at TIMESTAMPTZ NOT NULL,
  FOREIGN KEY (user_id) REFERENCES users(user_id) ON DELETE CASCADE
);

CREATE TABLE IF NOT EXISTS friend_requests (
    sender_id INT NOT NULL,
    receiver_id INT NOT NULL,
    sent_on TIMESTAMPTZ NOT NULL,
    is_confirmed BOOLEAN NOT NULL DEFAULT 'no',
    PRIMARY KEY (sender_id, receiver_id),
    FOREIGN KEY (sender_id) REFERENCES users(user_id) ON DELETE CASCADE,
    FOREIGN KEY (receiver_id) REFERENCES users(user_id) ON DELETE CASCADE,
    CONSTRAINT friend_requests_users CHECK (sender_id != receiver_id)
);

CREATE TABLE IF NOT EXISTS friends (
    user_id_1 INT NOT NULL,
    user_id_2 INT NOT NULL,
    PRIMARY KEY (user_id_1, user_id_2),
    FOREIGN KEY (user_id_1) REFERENCES users(user_id) ON DELETE CASCADE,
    FOREIGN KEY (user_id_2) REFERENCES users(user_id) ON DELETE CASCADE,
    CONSTRAINT friends_users CHECK (user_id_1 != user_id_2)
);

CREATE TABLE IF NOT EXISTS archive_parts (
    part_id SERIAL,
    winner SERIAL,
    loser SERIAL,
    duration_ms BIGINT,
    date TIMESTAMPTZ,
    CONSTRAINT pk_archive_parts PRIMARY KEY (part_id),
    CONSTRAINT fk_archive_parts_users_winner FOREIGN KEY (winner) REFERENCES users(user_id) ON DELETE CASCADE,
    CONSTRAINT fk_archive_parts_Users_loser FOREIGN KEY (loser) REFERENCES users(user_id) ON DELETE CASCADE,
    CONSTRAINT archive_parts_participants CHECK (winner != loser),
    CONSTRAINT archive_parts_duration CHECK (duration_ms > 0)
);

CREATE TABLE IF NOT EXISTS part_proposal (
    requester_id INT,
    opponent_id INT,
    accepted BOOLEAN NULL DEFAULT NULL,
    CONSTRAINT pk_part_proposal PRIMARY KEY (requester_id),
    CONSTRAINT fk_part_proposal_requester FOREIGN KEY (requester_id) REFERENCES users(user_id) ON DELETE CASCADE,
    CONSTRAINT fk_part_proposal_participant FOREIGN KEY (opponent_id) REFERENCES users(user_id) ON DELETE CASCADE,
    CONSTRAINT part_proposal_requester_participant CHECK (requester_id != opponent_id)
);
```

**/services/database/scripts/seed.sql**:
insert de valeurs définies dans la base de donnée:
```sql
/*
you can execute this script with this commmand: 
psql -U <username> -d <database> -f <file>
 */

INSERT INTO users (username, password)
VALUES
  ('Alice', '$2b$10$DKmsc6Eu6XRrH12.lfDXtOpwJCjv2PY/yeF.JFvq7mYmGxkxHexYy'),
  ('Bob', '$2b$10$gUAEPvIII84sUhj5GLdNIenaWOO7dGaMcYYKwa7dRRKLAdMBRtXsu'),
  ('Carol', '$2b$10$264n.YkC22xkurkkt7rrH.VnWQHJGd2xWGxYd7hIIvSn36n2oiHFe'),
  ('David', '$2b$10$iV4QX6gxN5r2thZRVMawLuoIkSdlQS1hylSupdGXzCftcP0NhfE6y'),
  ('Eve', '$2b$10$rLP5JS6qlQ6u1EnxbhuSMe4dxesn2A11tW/V7BFv73ZKKSirKrYEW'),
  ('Frank', '$2b$10$7SDyD77lhVgzq81P.itBTuI8TN0cuF27sKnORN2x4boaBgMZkEI2e'),
  ('Grace', '$2b$10$8yprbs6QksbUeRGGIqHIge2CGH0ulZFzMgPl7dQ8Ez0KxVmjB0ww.'),
  ('Harry', '$2b$10$XU8O2.V86SIeL6KD/lCqqOGRLaihJcM94k9Yy1AnJQxXnkuv07JqG'),
  ('Irene', '$2b$10$Uo.576WqbP7l7zcHr2SN7./Dw/iEq9HyZ/7wGVh/pifGSCviyu6Sq'),
  ('Quinn', '$2b$10$d/fCrQl3RBSV7BaSJDq0yel0X2lCoNgo5fpmhxdvPbscek8BKUcNO');

INSERT INTO roles (role_id, name)
VALUES
  (0, 'suspended'),
  (1, 'user'),
  (2, 'admin');

INSERT INTO users_roles (user_id, role_id)
VALUES
  (1, 1),
  (2, 1),
  (3, 1),
  (4, 1),
  (5, 1),
  (6, 1),
  (7, 1),
  (8, 1),
  (9, 1),
  (10, 1);

INSERT INTO sessions (user_id, uuid, expires_at)
VALUES
  (1, 'b531c4e2-3459-4e83-955c-942f71d52133', '2023-10-15 08:43:46.562+00'),
  (2, 'b531c4e2-3459-4e83-955c-942f71d52134', '2023-10-16 08:43:46.562+00'),
  (3, 'b531c4e2-3459-4e83-955c-942f71d52135', '2023-10-17 08:43:46.562+00'),
  (4, 'b531c4e2-3459-4e83-955c-942f71d52136', '2023-10-18 08:43:46.562+00'),
  (5, 'b531c4e2-3459-4e83-955c-942f71d52137', '2023-10-19 08:43:46.562+00');

INSERT INTO archive_parts (winner, loser, duration_ms, date)
VALUES
  (1, 2, 120000, CURRENT_TIMESTAMP),
  (3, 2, 90000, CURRENT_TIMESTAMP + INTERVAL '2' DAY),
  (4, 5, 12245, CURRENT_TIMESTAMP + INTERVAL '3' DAY),
  (3, 1, 45784, CURRENT_TIMESTAMP + INTERVAL '4' DAY),
  (2, 3, 45784, CURRENT_TIMESTAMP + INTERVAL '5' DAY);
```

**/services/database/scripts/initialization.sh**:
Permet simplement l'initialisation de la base de donnée depuis un script bien réalisé qui va chercher le fichier ```schemas.sql``` contenant le schéma de la DB:

```bash
#!/bin/bash
set e

psql -v ON_ERROR_STOP=1 --username "$POSTGRES_USER" --dbname "$POSTGRES_DB" <<-EOSQL
  CREATE DATABASE pocketbot;
EOSQL

psql -U "$POSTGRES_USER" -d "$POSTGRES_DB" -f scripts/schemas.sql
```



**/services/web/Dockerfile** :
Spécifie comment construire l'image du conteneur pour votre application Svelte Kit et on définit aussi les variables d'environnement pour la connexion à la base de données et l'URL de l'API.

```Dockerfile
FROM node:18-alpine

ENV POSTGRES_HOST=postgres
ENV POSTGRES_PORT=5432
ENV POSTGRES_DATABASE=pocketbot
ENV POSTGRES_USER=pocketuser
ENV POSTGRES_PASSWORD=2jP0iPXZcAsRRP2IP8zfTYW1U
ENV API_URL=165.227.146.55

WORKDIR /home/pocketbot/
RUN npm i connect serve-static
RUN npm i -g vite
RUN npm i
RUN npm i argon2

COPY svelte-kit/ /home/pocketbot/

RUN vite build

EXPOSE 80

CMD ["npm", "run", "preview"]

```

**/services/web/svelte-kit**:
contient votre site svelte avec tout les dossiers présents.

## Déploiement :
Ouvrez un terminal dans le répertoire du votre projet et Exécuter la commande suivante pour construire et lancer les conteneurs en arrière-plan : ```docker-compose up -d```
Docker Compose utilisera les instructions des fichiers pour construire les images et démarrer les conteneurs.

## Accès :
Une fois les conteneurs démarrés, l'application Svelte Kit sera accessible sur votre machine locale via le port 80.
Vous pouvez accéder à votre application dans un navigateur.

## Arrêt :

Pour arrêter les conteneurs en conservant les volumes, utiliser la commande :
```docker-compose down```