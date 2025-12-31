# Comparaison des Clients HTTP Synchrones Spring

Projet de comparaison des différents clients HTTP synchrones Spring avec intégration Eureka et Consul pour la découverte de services.

## Description

Ce projet compare trois approches pour effectuer des appels HTTP synchrones dans une architecture de microservices Spring :
- RestTemplate (approche traditionnelle)
- OpenFeign (approche déclarative)
- WebClient (approche réactive moderne)

Le projet intègre également la découverte de services via Eureka et Consul.

## Technologies

- Spring Boot 3.2.0
- Spring Cloud 2023.0.0
- Eureka Server
- Consul
- RestTemplate
- OpenFeign
- WebClient
- Java 17

## Architecture

Le projet contient plusieurs microservices :

- **discovery-service** - Serveur Eureka pour la découverte de services
- **service-voiture** - Service de gestion des voitures
- **service-client** - Service de gestion des clients avec trois implémentations de clients HTTP

## Installation

### Prérequis

- Java 17 ou supérieur
- Maven 3.6 ou supérieur

### Installation des dépendances

```bash
mvn clean install
```

## Utilisation

### 1. Démarrer le service de découverte Eureka

```bash
cd discovery-service
mvn spring-boot:run
```

Le service sera accessible à l'adresse : `http://localhost:8761`

### 2. Démarrer le service voiture

```bash
cd service-voiture
mvn spring-boot:run
```

### 3. Démarrer le service client

```bash
cd service-client
mvn spring-boot:run
```

## Endpoints

### Service Voiture

- `GET /voitures` - Liste des voitures
- `GET /voitures/{id}` - Détails d'une voiture
- `POST /voitures` - Créer une voiture
- `PUT /voitures/{id}` - Mettre à jour une voiture
- `DELETE /voitures/{id}` - Supprimer une voiture

### Service Client

- `GET /clients` - Liste des clients
- `GET /clients/{id}` - Détails d'un client avec ses voitures

## Découverte de Services

Le projet utilise Eureka pour la découverte automatique des services. Une configuration alternative avec Consul est également disponible.

## Comparaison des Clients

| Client | Type | Avantages | Inconvénients |
|--------|------|-----------|---------------|
| RestTemplate | Synchrone | Simple, bien connu | Obsolète, verbeux |
| Feign | Synchrone | Déclaratif, élégant | Configuration limitée |
| WebClient | Sync/Async | Moderne, flexible | Courbe d'apprentissage |

## Auteur

Fadoua Ougas
