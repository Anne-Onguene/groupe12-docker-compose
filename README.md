# Portail du campus - Groupe 12

Membres : Salif, Serena, Anne

## Partie 2 : limites et améliorations

### Que se passe-t-il si gateway s'arrête ?
Le portail et Adminer deviennent inaccessibles depuis le poste, car gateway est le seul service qui publie un port (127.0.0.1:8080). Les serveurs web-a, web-b et la base continuent de tourner, mais personne ne peut les joindre de l'extérieur. Gateway est donc un point de défaillance unique.

### Que se passe-t-il si le poste hôte s'arrête ?
Tous les conteneurs s'arrêtent avec lui : le service est totalement indisponible. Les données de la base survivent grâce au volume db_data, mais le site ne répond plus tant que le poste n'est pas relancé.

### Modification proposée
Ajouter `restart: unless-stopped` à tous les services, pour qu'ils redémarrent automatiquement après une panne ou un redémarrage du poste.

### Problème rencontré
Au premier démarrage, le service gateway restait à l'état Created et le port 8080 était refusé, avec l'erreur « port is already allocated ». Cause : un ancien conteneur d'un TP précédent (tp4-anne-web-1) occupait déjà le port 8080. Je l'ai trouvé avec la commande docker ps --format "table {{.Names}}\t{{.Ports}}", puis arrêté avec docker stop tp4-anne-web-1 tp4-anne-db-1. Ensuite, docker compose up -d a démarré gateway sans erreur.
