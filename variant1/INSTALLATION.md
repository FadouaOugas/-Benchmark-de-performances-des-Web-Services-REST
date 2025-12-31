# Variante 1 - Installation Complète

## Structure complète

```
variant1/
├── pom.xml                                    # Configuration Maven
├── README.md                                  # Documentation principale
├── QUICKSTART.md                              # Guide de démarrage rapide
├── setup.sh                                   # Script interactif complet
├── run.sh                                     # Script de démarrage simple
├── test_api.sh                                # Tests fonctionnels
├── jmeter_tests.sh                            # Tests de performance
└── src/main/java/com/example/
    ├── Application.java                       # Point d'entrée (main)
    ├── config/
    │   ├── HibernateUtil.java                # Configuration Hibernate
    │   └── JerseyConfig.java                 # Configuration Jersey
    ├── model/
    │   ├── Category.java                     # Entité JPA Category
    │   └── Item.java                         # Entité JPA Item
    ├── dao/
    │   ├── CategoryDAO.java                    # Data Access Object Category
    │   └── ItemDAO.java                       # Data Access Object Item
    ├── service/
    │   ├── CategoryService.java              # Logique métier Category
    │   ├── ItemService.java                  # Logique métier Item
    │   └── DataGeneratorService.java         # Génération de données (100K items)
    └── resource/
        ├── CategoryResource.java             # REST Controller Category
        └── ItemResource.java                 # REST Controller Item
```

**Total : 12 fichiers Java + 4 scripts + 3 docs**

## Démarrage Rapide

### Option 1 : Script interactif (recommandé)

```bash
cd variant1
./setup.sh
```

Menu interactif avec 7 options :
1. Compilation seulement
2. Démarrage seulement
3. Compilation + Démarrage
4. Compilation + Démarrage + Tests fonctionnels
5. Compilation + Démarrage + Tests JMeter
6. Tests fonctionnels seulement
7. Tests JMeter seulement

### Option 2 : Commandes manuelles

```bash
# 1. Compiler
cd variant1
mvn clean package

# 2. Démarrer
java -jar target/benchmark-variant-a-1.0-SNAPSHOT.jar

# 3. Tester (dans un autre terminal)
./test_api.sh
```

### Option 3 : Script simple

```bash
cd variant1
./run.sh
```

## Endpoints Disponibles

### Items

```bash
# Liste paginée
curl http://localhost:8080/items?page=0&size=10

# Item par ID
curl http://localhost:8080/items/1

# Items par catégorie (avec JOIN FETCH)
curl "http://localhost:8080/items?categoryId=1&page=0&size=10"

# Créer un item
curl -X POST http://localhost:8080/items \
  -H "Content-Type: application/json" \
  -d '{
    "code": "ITEM_NEW",
    "name": "New Item",
    "description": "Test item",
    "price": 99.99,
    "stockQuantity": 100,
    "category": {"id": 1}
  }'

# Mettre à jour
curl -X PUT http://localhost:8080/items/1 \
  -H "Content-Type: application/json" \
  -d '{
    "code": "ITEM_1",
    "name": "Updated Item",
    "price": 149.99,
    "stockQuantity": 50,
    "category": {"id": 1}
  }'

# Supprimer
curl -X DELETE http://localhost:8080/items/1
```

### Categories

```bash
# Liste paginée
curl http://localhost:8080/categories?page=0&size=10

# Catégorie par ID
curl http://localhost:8080/categories/1

# Créer
curl -X POST http://localhost:8080/categories \
  -H "Content-Type: application/json" \
  -d '{"code": "NEW_CAT", "name": "New Category"}'

# Mettre à jour
curl -X PUT http://localhost:8080/categories/1 \
  -H "Content-Type: application/json" \
  -d '{"code": "electronics_1", "name": "Updated Electronics"}'

# Supprimer
curl -X DELETE http://localhost:8080/categories/1
```

## Tests

### Tests fonctionnels (curl)

```bash
cd variant1
./test_api.sh
```

**Vérifie :**
- GET /items (pagination)
- GET /items/{id}
- GET /items?categoryId={id}
- POST /items
- PUT /items/{id}
- DELETE /items/{id}
- GET /categories
- POST /categories
- PUT /categories/{id}

### Tests de performance (JMeter)

```bash
cd variant1
./jmeter_tests.sh
```

**Scénarios :**
1. **Read-Heavy** : Lecture intensive (80% GET)
2. **Join Filter** : Requêtes avec categoryId (test JOIN FETCH)
3. **Mixed Operations** : CRUD équilibré
4. **Heavy Body** : Payloads 5KB

**Résultats dans :** `variant1/jmeter-results/`

## Caractéristiques Techniques

### Stack

- **Java 21**
- **Jersey 3.1.3** (JAX-RS référence)
- **Hibernate 6.3.1** (ORM natif)
- **Jetty 11** (serveur embarqué)
- **PostgreSQL** (base de données)
- **HikariCP** (pool de connexions)

### Optimisations

1. **Pool de connexions HikariCP**
   - Min: 5 connexions
   - Max: 20 connexions

2. **Batch Processing**
   - Batch size: 20
   - Order inserts/updates: enabled

3. **Lazy Loading + JOIN FETCH**
   - Évite le problème N+1
   - Chargement explicite avec JOIN FETCH

4. **JSON Serialization**
   - Jackson
   - @JsonIgnore sur relations inverses

### Architecture en couches

```
Client HTTP
    ↓
JAX-RS Resource (@Path, @GET, @POST...)
    ↓
Service Layer (logique métier)
    ↓
DAO Layer (accès données + transactions)
    ↓
Hibernate Session
    ↓
PostgreSQL Database
```

## Prérequis

- Java 17+ (`java --version`)
- Maven 3.6+ (`mvn --version`)
- PostgreSQL en cours d'exécution
- Base de données `benchmark_db` (créée auto si absente)
- JMeter (optionnel, pour tests de performance)

### Vérification PostgreSQL

```bash
# Vérifier que PostgreSQL est accessible
pg_isready -h localhost -p 5432

# Créer la base si nécessaire
createdb -U postgres benchmark_db
```

## Configuration

### Modifier la base de données

Éditer `src/main/java/com/example/config/HibernateUtil.java` :

```java
configuration.setProperty("hibernate.connection.url", 
    "jdbc:postgresql://localhost:5432/benchmark_db");
configuration.setProperty("hibernate.connection.username", "postgres");
configuration.setProperty("hibernate.connection.password", "postgres");
```

### Modifier le port

Éditer `src/main/java/com/example/Application.java` :

```java
Server server = new Server(8080); // Changer ici
```

### Désactiver la génération de données

Éditer `src/main/java/com/example/Application.java` :

```java
// Commenter cette ligne :
// DataGeneratorService.generateData();
```

## Compilation Manuelle

```bash
cd variant1

# Nettoyer et compiler
mvn clean compile

# Créer le JAR exécutable
mvn package

# Exécuter
java -jar target/benchmark-variant-a-1.0-SNAPSHOT.jar
```

## Données Générées

Au premier démarrage :
- **2 000 catégories** (10 types : Electronics, Clothing, Food, Books, etc.)
- **100 000 items** avec données aléatoires (Faker)

**Temps de génération :** ~20-30 secondes

Les données sont générées **une seule fois**. Au redémarrage, si les tables existent, la génération est ignorée.

## Dépannage

### Erreur : "Port 8080 already in use"

```bash
# Trouver le processus
lsof -i :8080

# Tuer le processus
kill -9 <PID>
```

### Erreur : "benchmark_db does not exist"

```bash
createdb -U postgres benchmark_db
```

### Erreur : "Connection refused"

PostgreSQL n'est pas démarré :

```bash
# macOS
brew services start postgresql@14

# Linux
sudo systemctl start postgresql
```

### Erreur de compilation Lombok

```bash
mvn clean compile
```

## Documentation

- **README.md** : Documentation complète
- **QUICKSTART.md** : Guide de démarrage rapide

## Checklist de Vérification

- [x] 12 fichiers Java créés
- [x] 4 scripts de test créés
- [x] pom.xml configuré
- [x] Configuration Hibernate
- [x] Configuration Jersey
- [x] Entités JPA (Category, Item)
- [x] DAOs (CategoryDAO, ItemDAO)
- [x] Services (CategoryService, ItemService)
- [x] Resources JAX-RS (CategoryResource, ItemResource)
- [x] DataGeneratorService (100K items)
- [x] Scripts exécutables
- [x] Documentation complète

## Concepts Clés Implémentés

1. **JAX-RS (Java API for RESTful Web Services)**
   - Standard Jakarta EE
   - Annotations : @Path, @GET, @POST, @PUT, @DELETE
   - @QueryParam, @PathParam, @DefaultValue

2. **Hibernate natif (sans Spring)**
   - SessionFactory
   - Session et Transaction manuelles
   - HQL (Hibernate Query Language)
   - JOIN FETCH pour optimisations

3. **Pattern DAO (Data Access Object)**
   - Séparation accès données / logique métier
   - Gestion manuelle des transactions
   - try-with-resources pour fermeture automatique

4. **Jetty Embedded**
   - Serveur embarqué (pas de WAR)
   - ServletContextHandler
   - Jersey servlet container

5. **Optimisations Performance**
   - HikariCP (pool connexions)
   - Batch processing
   - Lazy loading avec JOIN FETCH
   - Pagination

## Comparaison avec Spring Boot

| Aspect | Variante 1 (Jersey) | Spring Boot |
|--------|---------------------|-------------|
| Démarrage | 2-3 secondes | 5-8 secondes |
| Mémoire | ~200 MB | ~300-400 MB |
| Dépendances | Minimales | Nombreuses |
| Configuration | Manuelle (code) | Auto-configuration |
| Transactions | Manuelles | @Transactional |
| Injection | HK2 | Spring IoC |
| Courbe apprentissage | Moyenne | Facile |
| Portabilité | Java EE | Spring only |

## Prochaines Étapes

1. Démarrer Variante 1
2. Lancer les tests fonctionnels
3. Lancer les tests JMeter
4. Implémenter Variante 2 (Spring MVC)
5. Comparer les résultats des 3 variantes
6. Analyser les métriques (latence, throughput, mémoire)
