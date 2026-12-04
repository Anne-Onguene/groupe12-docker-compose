# Portail du campus - Groupe 12

Membres : Salif, Serena, Anne

## Partie 1 : architecture, démarrage et preuves (lot A)

### Répartition
- Salif : portail, serveurs web, démarrage (lot A)
- Serena : reverse proxy, réseaux, port (lot B)
- Anne : base de données, persistance, limites, dépôt Git (lot C)

### Schéma d'architecture

    Toi (navigateur ou curl)
              |
              |  port 8080 (seul port publié)
              v
         [ gateway ]  <- la porte d'entrée (Nginx 1.28.0)
           /       \
          /         \
     web_net      admin_net
        |              |
    [web-a] [web-b]  [adminer]
                       |
                    data_net
                       |
                     [ db ]  <- MariaDB 11.4, volume db_data

- web_net : gateway, web-a, web-b
- admin_net : gateway, adminer
- data_net : adminer, db
- gateway et db n'ont aucun réseau en commun : la base n'est pas joignable depuis le proxy.
- Adresses : http://localhost:8080 (portail), http://localhost:8080/sante (santé), http://db.localhost:8080 (Adminer).

### Étapes de démarrage
1. Cloner le dépôt : `git clone https://github.com/Anne-Onguene/groupe12-docker-compose.git`
2. Entrer dans le dossier : `cd groupe12-docker-compose`
3. Créer le fichier de paramètres : `cp .env.example .env`, puis remplacer les mots de passe d'exemple par de vrais mots de passe (le fichier .env n'est jamais envoyé sur Git).
4. Démarrer : `docker compose up -d --build`
5. Vérifier : `docker compose ps` doit montrer les 5 services, avec db en healthy.
6. Si le port 8080 est déjà pris par un autre conteneur, l'arrêter avec `docker stop <nom>`, puis relancer `docker compose up -d`.

### Image du portail
portail/Dockerfile construit l'image portail-campus:1.0 à partir de nginx:1.28.0-alpine. Il copie index.html (page « Portail du campus - Groupe 12 ») et default.conf, qui ajoute l'en-tête `X-Served-By` avec le nom d'hôte du conteneur. web-a (build) et web-b utilisent la même image.

### Test A : construction et accès
- Commandes : `docker compose ps`, `docker compose images web-a web-b`, `curl -i http://127.0.0.1:8080/`, `curl -i http://127.0.0.1:8080/sante`, `curl -I -H "Host: db.localhost" http://127.0.0.1:8080/`
- Résultat : les 5 services tournent (gateway, web-a, web-b, adminer, db en healthy). web-a et web-b ont le même IMAGE ID, 471b08605537. Le portail répond 200 OK avec X-Served-By, /sante répond « OK », db.localhost répond 200 OK (Adminer).
- Ce que ça prouve : l'ensemble se construit et répond sur les trois adresses, et les deux serveurs sortent de la même image.

### Test D : panne d'un serveur web
- Commandes : `docker compose stop web-a`, puis 5 fois `curl -s -D - -o /dev/null http://127.0.0.1:8080/ | grep -i x-served-by`, puis `docker compose start web-a`
- Résultat : les 5 réponses portent X-Served-By: web-b, sans erreur. web-a est ensuite relancé (Started).
- Ce que ça prouve : le proxy envoie tout à web-b quand web-a est arrêté, le portail reste disponible.

## Partie 2 : limites et améliorations

### Que se passe-t-il si gateway s'arrête ?
Le portail et Adminer deviennent inaccessibles depuis le poste, car gateway est le seul service qui publie un port (127.0.0.1:8080). Les serveurs web-a, web-b et la base continuent de tourner, mais personne ne peut les joindre de l'extérieur. Gateway est donc un point de défaillance unique.

### Que se passe-t-il si le poste hôte s'arrête ?
Tous les conteneurs s'arrêtent avec lui : le service est totalement indisponible. Les données de la base survivent grâce au volume db_data, mais le site ne répond plus tant que le poste n'est pas relancé.

### Modification proposée
Ajouter `restart: unless-stopped` à tous les services, pour qu'ils redémarrent automatiquement après une panne ou un redémarrage du poste.

### Problème rencontré
Au premier démarrage, le service gateway restait à l'état Created et le port 8080 était refusé, avec l'erreur « port is already allocated ». Cause : un ancien conteneur d'un TP précédent (tp4-anne-web-1) occupait déjà le port 8080. Je l'ai trouvé avec la commande docker ps --format "table {{.Names}}\t{{.Ports}}", puis arrêté avec docker stop tp4-anne-web-1 tp4-anne-db-1. Ensuite, docker compose up -d a démarré gateway sans erreur.

## Preuves de mes tests (lot C)

### Test E : panne de la base
- Commande : `docker compose stop db`
- Résultat : gateway, web-a, web-b et adminer restent actifs. `curl http://127.0.0.1:8080/sante` répond `200 OK` (« OK ») et `curl -I http://127.0.0.1:8080/` répond `200 OK`. Depuis Adminer, le nom `db` n'est plus résolu.
- Reprise : `docker compose start db`, puis `db` redevient healthy.
- Ce que ça prouve : le portail ne dépend pas de la base, seul Adminer est touché par la panne.

### Test F : persistance
- Commandes : création de la table `preuve` avec une ligne « test persistance », puis `docker compose down` et `docker compose up -d`.
- Résultat : la ligne est toujours présente après le redémarrage.
- Ce que ça prouve : les données sont stockées dans le volume `db_data`, pas dans le conteneur.
- Option `-v` : `docker compose down -v` supprimerait aussi le volume `db_data`, et donc toutes les données de la base seraient perdues.

## Preuves du lot B : reverse proxy, réseaux, port

### Test B : répartition
- Commandes : 10 fois `curl -s -D - -o /dev/null http://127.0.0.1:8080/ | grep -i x-served-by`, puis `docker compose logs --tail 12 gateway`, puis `docker inspect -f '{{.Name}} {{range .NetworkSettings.Networks}}{{.IPAddress}} {{end}}' web-a web-b`
- Résultat : sur 10 requêtes, 4 ont été servies par web-a et 6 par web-b. Les deux premières sont allées à web-b, puis les réponses alternent. Les journaux de gateway montrent pour chaque requête `path=/`, `status=200`, `upstream_status=200` et l'adresse du serveur utilisé : 172.21.0.2 est web-a et 172.21.0.3 est web-b (adresses relevées avec docker inspect), ce qui correspond à l'en-tête X-Served-By reçu.
- Ce que ça prouve : le proxy répartit les requêtes entre les deux serveurs, et le journal permet de savoir quel serveur a répondu à chaque requête.

### Test C : réseaux et ports
- Commandes : `docker network inspect` sur web_net, admin_net et data_net (avec le préfixe groupe12-docker-compose_), puis `docker compose ps --format "table {{.Service}}\t{{.Ports}}"`
- Résultat : web_net contient gateway, web-a et web-b. admin_net contient gateway et adminer. data_net contient db et adminer. gateway et db n'ont aucun réseau en commun. Seul gateway publie un port : 127.0.0.1:8080->80/tcp. adminer, db, web-a et web-b n'exposent que leur port interne.
- Ce que ça prouve : la base de données n'est pas joignable depuis gateway ni depuis l'extérieur, et le seul point d'entrée du système est le port 8080 de gateway, ouvert uniquement sur la machine locale.

### Vérification du schéma
Le schéma de la partie 1 correspond au déploiement réel : les trois réseaux, leurs membres et le port unique ont été relevés avec les commandes du test C.
