# Benchmark de Performances - Microservices REST

Projet refactorisé et personnalisé pour l'analyse comparative des performances de différentes variantes d'architecture de microservices avec tests de charge JMeter.

## Description

Ce projet permet de comparer les performances de différentes architectures de microservices REST en utilisant Apache JMeter pour les tests de charge. Il inclut plusieurs variantes d'implémentation permettant d'évaluer les différences de performance, de consommation mémoire et de temps de réponse.

## Stack Technique

- **Spring Boot 3.x**
- **Java 17/21**
- **Apache JMeter**
- **PostgreSQL**
- **Docker**
- **Prometheus & Grafana** (monitoring)

## Structure du Projet

Le projet contient plusieurs variantes d'architecture testées :

- **variant1** - Architecture Jersey (JAX-RS) + Hibernate
- **variant2** - Architecture Spring Boot optimisée
- **variant3** - Architecture Spring Data REST

Chaque variante inclut ses résultats de benchmarks dans le dossier `jmeter-results/`.

## Types de Tests

Les tests de performance incluent :

- **read_heavy** - Charge importante en lecture
- **heavy_body** - Requêtes avec payloads volumineux
- **join_filter** - Opérations complexes (jointures/filtres)
- **mixed** - Charge mixte lecture/écriture

## Installation

### Prérequis

- Java 17 ou supérieur
- Maven 3.6+
- PostgreSQL
- Apache JMeter (optionnel, pour les tests de charge)
- Docker et Docker Compose (optionnel, pour le monitoring)

### Configuration

1. Cloner ou télécharger le projet
2. Configurer la base de données PostgreSQL dans les fichiers de configuration
3. Installer les dépendances Maven : `mvn clean install`

## Utilisation

### Lancer tous les benchmarks

```bash
./run_all_benchmarks.sh
```

### Lancer un benchmark spécifique

```bash
cd variant1
jmeter -n -t scenario_test.jmx -l results.jtl -e -o report/
```

### Démarrer le monitoring

```bash
./start-monitoring.sh
```

## Visualisation des Résultats

Les résultats HTML sont générés dans `jmeter-results/` pour chaque scénario de test.

Ouvrez `index.html` dans un navigateur pour visualiser :
- Temps de réponse
- Throughput
- Taux d'erreur
- Statistiques personnalisées

## Analyse des Résultats

Chaque rapport JMeter inclut :

- **Dashboard** - Vue d'ensemble des performances
- **Response Times Over Time** - Évolution temporelle
- **Throughput** - Débit de transactions
- **Active Threads** - Utilisation des threads
- **Latencies** - Analyse de latence

## Auteur

**Fadoua Ougas**
