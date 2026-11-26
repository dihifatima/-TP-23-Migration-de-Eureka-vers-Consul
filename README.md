# TP23 : Migration de Eureka vers Consul
 
Application **microservices Spring Cloud** (gestion de voitures et de  clients) utilisée pour migrer la découverte de services de **Netflix Eureka** vers **HashiCorp Consul**.
 
- **Étudiante** : Dihi Fatima, 2DSI, EMSI Marrakech
- **Module** : JEE / Microservices
- **Dépôt** : https://github.com/dihifatima/-TP-23-Migration-de-Eureka-vers-Consul
---
 
## 1. Objectif
 
1. Faire fonctionner une architecture microservices avec **Eureka** (service discovery) et **Spring Cloud Gateway**.
2. Remplacer Eureka par **Consul** sans changer la logique métier.
3. Vérifier l'enregistrement des services et le routage via la Gateway.
---
 
## 2. Architecture
 
```
                    ┌────────────────────┐
   Navigateur  ───► │  Gateway  :8888    │
                    └─────────┬──────────┘
                              │ routes dynamiques (par nom de service)
          ┌───────────────────┴───────────────────┐
          ▼                                       ▼
┌───────────────────┐   RestTemplate    ┌───────────────────┐
│ SERVICE-CAR :8082 │ ────────────────► │SERVICE-CLIENT:8081│
│  DB: carservicedb │  (via la Gateway) │ DB: clientservicedb│
└─────────┬─────────┘                   └─────────┬─────────┘
          └───────────── MySQL :3306 ─────────────┘
 
   Discovery : Eureka Server :8761   ──►   Consul :8500 (après migration)
```
 
| Module | Rôle | Port | Nom du service |
|---|---|---|---|
| `server_eureka` | Serveur Eureka (`@EnableEurekaServer`) | 8761 | n/a |
| `gateway` | Spring Cloud Gateway, routes générées par la découverte | 8888 | `Gateway` |
| `client` | CRUD des clients (JPA + MySQL) | 8081 | `SERVICE-CLIENT` |
| `car` | Voitures, appelle `SERVICE-CLIENT` pour enrichir la réponse | 8082 | `SERVICE-CAR` |
 
---
 
## 3. Technologies
 
- Java **17**, Spring Boot **3.2.0**, Spring Cloud **2023.0.0**
- Spring Data JPA / Spring Data REST, Hibernate, Lombok
- Spring Cloud Gateway, Netflix Eureka, **Spring Cloud Consul**
- MySQL 8, Maven (wrapper `mvnw` inclus)
---
 
## 4. Structure du projet
 
```
TP23_Migration_de_Eureka_vers_Consul/
├── server_eureka/   # Serveur Eureka
├── gateway/         # API Gateway
├── client/          # Microservice Client
└── car/             # Microservice Car
```
 
---
 
## 5. Prérequis
 
- JDK 17+
- Maven (ou `mvnw` fourni)
- Docker (pour MySQL et Consul), ou MySQL/Consul installés localement
- Connexion Internet pour la première résolution des dépendances Maven
---
 
## 6. Lancer l'infrastructure
 
### MySQL (Docker)
 
```bash
docker run -d --name mysql-tp23 -p 3306:3306 -e MYSQL_ALLOW_EMPTY_PASSWORD=yes mysql:8.0
```
 
Les bases `carservicedb` et `clientservicedb` sont créées automatiquement (`createDatabaseIfNotExist=true`). La configuration actuelle utilise `root` avec **mot de passe vide**, d'où `MYSQL_ALLOW_EMPTY_PASSWORD=yes`.
 
### Consul (Docker)
 
```bash
docker run -d --name consul -p 8500:8500 hashicorp/consul:latest agent -dev -client=0.0.0.0
```
 
Interface : http://localhost:8500
 
---
 
## 7. Démarrage des services
 
Ordre recommandé, un terminal par module (`cd <module>`) :
 
```bash
./mvnw spring-boot:run      # Windows : mvnw.cmd spring-boot:run
```
 
1. **Phase Eureka** : `server_eureka`, puis `client`, `car`, `gateway`
2. **Phase Consul** : lancer Consul, puis `client`, `car`, `gateway` (sans `server_eureka`)
Pour compiler sans exécuter les tests (ils démarrent le contexte Spring complet et exigent MySQL) :
 
```bash
./mvnw clean install -DskipTests
```
 
---
 
## 8. Migration Eureka vers Consul
 
### Dans le `pom.xml` de chaque service (`client`, `car`, `gateway`)
 
Remplacer
 
```xml
<dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-starter-netflix-eureka-client</artifactId>
</dependency>
```
 
par
 
```xml
<dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-starter-consul-discovery</artifactId>
</dependency>
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-actuator</artifactId>
</dependency>
```
 
L'**actuator** est nécessaire : Consul s'en sert pour le health check (`/actuator/health`).
 
### Dans `application.yml` de chaque service
 
```yaml
spring:
  cloud:
    consul:
      host: localhost
      port: 8500
      discovery:
        health-check-path: /actuator/health
        prefer-ip-address: true
```
 
### Supprimer
 
- le module `server_eureka` (plus utilisé),
- toute propriété `eureka.*` restante,
- la dépendance `eureka-client` : garder les deux provoque des conflits d'enregistrement.
### Gateway
 
Le bean `DiscoveryClientRouteDefinitionLocator` fonctionne avec Consul sans modification : il s'appuie sur le `ReactiveDiscoveryClient`, quelle que soit l'implémentation. Les routes restent de la forme `http://localhost:8888/<NOM-DU-SERVICE>/...`.
 
---
 
## 9. API
 
Appels via la Gateway (port 8888) :
 
| Méthode | URL | Description |
|---|---|---|
| GET | `/SERVICE-CAR/api/car` | Liste des voitures, avec le client associé |
| GET | `/SERVICE-CAR/api/car/{id}` | Une voiture avec son client |
| GET | `/SERVICE-CLIENT/api/client` | Liste des clients |
| GET | `/SERVICE-CLIENT/api/client/{id}` | Un client |
 
Exemple de réponse de `GET /SERVICE-CAR/api/car/1` :
 
```json
{
  "id": 1,
  "brand": "Toyota",
  "model": "Corolla",
  "matricue": "12345-A-6",
  "client": { "id": 1, "nom": "Amine", "age": 30 }
}
```
 
(Le champ s'appelle `matricue` dans `CarResponse`.)
 
---
 
## 10. Vérification
 
- **Eureka** : http://localhost:8761, `SERVICE-CAR`, `SERVICE-CLIENT` et `GATEWAY` doivent apparaître.
- **Consul** : http://localhost:8500, onglet *Services*, les services doivent être **verts** (health check passing).
- Tester les URL du tableau de la section 9 avec le navigateur ou `curl`.
---
 
## 11. Problèmes fréquents
 
| Symptôme | Cause | Solution |
|---|---|---|
| `Communications link failure` / `Connection refused` au `mvn test` | MySQL non démarré | Lancer le conteneur MySQL, ou `-DskipTests` |
| `Non-resolvable parent POM ... No such host is known` | Pas d'accès Internet, Maven en mode hors ligne | Vérifier le réseau, décocher *Work offline*, puis `mvn clean install -U` |
| Service absent de Consul | Dépendance `actuator` manquante ou Consul arrêté | Ajouter l'actuator, vérifier `localhost:8500` |
| Service visible mais en rouge dans Consul | Health check inaccessible | Vérifier `/actuator/health` du service |
| `ms_rest_template` traité comme dépôt imbriqué par Git | Dossier `.git` interne | `git rm --cached <dossier>` puis supprimer le `.git` interne |
| Erreur 500 sur `/api/car` | `SERVICE-CLIENT` arrêté ou injoignable | Démarrer `client` d'abord |
 
---
 
## 12. Remarques sur le code
 
- `car` appelle `SERVICE-CLIENT` avec `RestTemplate` via l'URL fixe `http://localhost:8888/SERVICE-CLIENT` (donc **via la Gateway**), avec un timeout de 5 s.
- Les entités `Car` (table MySQL) et `Client` (simple DTO côté `car`) sont liées par `client_id`.
- `spring.jpa.hibernate.ddl-auto=update` : les tables sont créées automatiquement.
- Le fichier `.gitignore` de chaque module exclut déjà `target/`.
---
 
## 13. Pistes d'amélioration
 
- Utiliser `@LoadBalanced` sur le `RestTemplate` et appeler directement `http://SERVICE-CLIENT/...` au lieu de passer par la Gateway.
- Externaliser la configuration dans **Consul KV** (`spring-cloud-starter-consul-config`).
- Passer les identifiants MySQL en variables d'environnement.
- Ajouter un `docker-compose.yml` (MySQL + Consul + services).
 

<img width="873" height="495" alt="image" src="https://github.com/user-attachments/assets/c3e4257b-de49-42a0-93c4-b65dee951ffb" />
<img width="884" height="351" alt="image" src="https://github.com/user-attachments/assets/05c79c68-a0c6-47f2-9de9-2eccc01fe09a" />
<img width="925" height="387" alt="image" src="https://github.com/user-attachments/assets/a296a83d-68e5-4d56-a48e-717002fd712c" />

