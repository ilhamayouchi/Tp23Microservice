# TP — Migration Eureka -> Consul + Docker Compose

Projets : `client` (8081), `car` (8082), `gateway` (8888). `server_eureka` est supprimé (remplacé par Consul).

## Ce qui a changé (Étape 3)
- pom.xml : `spring-cloud-starter-netflix-eureka-client` -> `spring-cloud-starter-consul-discovery` (+ `spring-boot-starter-actuator`, requis pour le health check Consul)
- application.yml : section `spring.cloud.consul` (host/port 8500, prefer-ip-address, health check)
- `@EnableDiscoveryClient` sur Client, Car et Gateway
- Car : l'URL du client est configurable (`client.service.url`) ; 2 voitures de démo insérées si la table est vide

Remarque : dans l'énoncé, `discovery: SERVICE-CLIENT` n'est pas une syntaxe valide (discovery est un bloc, pas une chaîne).
Le nom du service vient de `spring.application.name`.

## Mode local (Étapes 2 à 4)
Prérequis : MySQL local sur 3306 (root, mot de passe vide — sinon `DB_PASSWORD=...`), Consul installé.

1. `consul agent -dev`   (Windows : `consul.exe agent -dev`) -> http://localhost:8500
2. Dans 3 terminaux : `cd client && mvn spring-boot:run`, puis `cd gateway && mvn spring-boot:run`, puis `cd car && mvn spring-boot:run`
3. Consul UI > Services : SERVICE-CLIENT, SERVICE-CAR, SERVICE-GATEWAY (passing en vert)

## Mode Docker (tout conteneurisé)
    docker compose up --build
Puis : Consul UI http://localhost:8500 (consul, mysql, client, gateway, car).
Arrêt : `docker compose down` (ajouter `-v` pour repartir de zéro).

## Tests (cmd Windows)
    curl http://localhost:8081/api/client
    curl http://localhost:8888/SERVICE-CLIENT/api/client
    curl http://localhost:8082/api/car
    curl http://localhost:8082/api/car/1
- `8081` : service client direct
- `8888/SERVICE-CLIENT/...` : appel via la Gateway, qui trouve le service grâce à Consul
- `8082/api/car` : voitures enrichies avec leur client (Car -> Gateway -> Client)

## Dépannage
- Service absent ou rouge dans Consul : vérifier /actuator/health (http://localhost:8081/actuator/health), et l'accès à Consul (CONSUL_HOST).
- Car renvoie une erreur 404/500 sur /api/car : Gateway ou Client pas encore enregistré, attendre ~10 s (le check Consul passe à "passing").
- Erreur MySQL : MySQL arrêté, mauvais mot de passe, mauvais port.
- Port occupé : arrêter l'ancien service (8081/8082/8888/8500).
