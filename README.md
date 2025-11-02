### TP 11 — Spring Data REST
---

#### Objectifs
- Exposer des entités JPA via Spring Data REST (CRUD auto, liens HATEOAS)
- Initialiser des données en base H2
- Utiliser des Projections
- Exposer les IDs
- Configurer la pagination et le tri
- Gérer les relations entre ressources
- Réaliser des requêtes de recherche

---

#### Prérequis
- Java 17+
- Maven 3.9+
- IDE (IntelliJ IDEA recommandé)

---

#### Lancer le projet
1. Ouvrir le dossier `spring-data-rest` dans l’IDE.
2. Lancer l’application `SpringDataRestApplication`.
3. L’API démarre sur `http://localhost:8082` (voir `application.properties`).

---

### Étapes réalisées

1. Étape 1 — Création du projet avec Spring Initializr
   - Dépendances sélectionnées : `Spring Data REST`, `Spring Data JPA`, `H2 Database`, `Lombok`, `Spring Boot DevTools`.

2. Étape 2 — Configuration H2
   - Configuration dans `application.properties` (H2 en mémoire, URL console H2, port 8082, etc.).

3. Étape 3 — Entité JPA
   - Entités principales : `Compte` et `Client`.

4. Étape 4 — Énumération `TypeCompte`
   - Valeurs utilisées : `EPARGNE`, `COURANT`.

5. Étape 5 — Repository JPA
   - `CompteRepository` et `ClientRepository` exposés automatiquement par Spring Data REST.

6. Étape 6 — Initialisation des données
   - Via un `CommandLineRunner` dans `SpringDataRestApplication` (3 comptes échantillons, et un client d’exemple).

7. Étape 7 — Exposition REST Spring Data REST
   - Endpoints de base sous `/api` avec liens HATEOAS.

8. Étape 8 — Projections
   - `CompteProjection1`, `CompteProjection2`, `ClientProjection` (exemples: `projection=solde`, `projection=mobile`, `projection=clientDetails`).

9. Étape 9 — Exposition des IDs
   - Activée afin d’afficher `id` dans les réponses JSON.

10. Étape 10 — Pagination & Tri
    - Paramètres `page`, `size`, `sort` supportés par défaut (exemple: `sort=solde,desc`).

11. Étape 11 — Liens et navigation entre ressources
    - Ressources `compte` ↔ `client` exposées avec liens; exemples d’accès via item et via association.

12. Étape 12 — Requêtes de recherche
    - Méthodes de recherche dans `CompteRepository` (ex: `findByType(TypeCompte type)` → `/api/comptes/search/byType?t=EPARGNE`).

---

### Captures d’écran d’exécution

- Démarrage de l’appli et initialisation des données dans l’IDE
  
  ![Run Spring Boot et logs](screens/2025-11-02_11h05_51.png)

- Listing des comptes — endpoint `/api/comptes`
  
  ![GET /api/comptes](screens/2025-11-02_11h25_38.png)

- Repository et exposition REST côté code (annotation `@RepositoryRestResource`)
  
  ![Repository REST](screens/2025-11-02_11h28_43.png)

- Projections sur Compte (exemple de projection mobile/solde)
  
  ![Projections côté code](screens/2025-11-02_11h32_21.png)

- Projection `solde` sur un compte
  
  ![GET /api/comptes/1?projection=solde](screens/2025-11-02_11h41_58.png)

- Projection `mobile` sur un compte
  
  ![GET /api/comptes/1?projection=mobile](screens/2025-11-02_11h42_35.png)

- Pagination (ex: `page=0&size=2`)
  
  ![GET /api/comptes?page=0&size=2](screens/2025-11-02_11h46_20.png)

- Tri descendant par `solde`
  
  ![GET /api/comptes?page=0&size=2&sort=solde,desc](screens/2025-11-02_11h49_36.png)

- Navigation compte → client (association)
  
  ![GET /api/clients/1/comptes](screens/2025-11-02_12h04_59.png)

- Récupération d’un client par id
  
  ![GET /api/clients/1](screens/2025-11-02_12h05_32.png)

- Projection `clientDetails` sur `/api/comptes/1/client`
  
  ![GET /api/comptes/1/client?projection=clientDetails](screens/2025-11-02_12h06_11.png)

- Recherche: comptes par type = EPARGNE
  
  ![GET /api/comptes/search/byType?t=EPARGNE](screens/2025-11-02_12h09_02.png)

- Recherche: comptes par type = COURANT
  
  ![GET /api/comptes/search/byType?t=COURANT](screens/2025-11-02_12h09_39.png)

---

### Endpoints utiles (exemples)
- GET `http://localhost:8082/api`
- GET `http://localhost:8082/api/comptes`
- GET `http://localhost:8082/api/comptes/1`
- GET `http://localhost:8082/api/comptes/1?projection=solde`
- GET `http://localhost:8082/api/comptes?page=0&size=2&sort=solde,desc`
- GET `http://localhost:8082/api/clients/1`
- GET `http://localhost:8082/api/clients/1/comptes`
- GET `http://localhost:8082/api/comptes/search/byType?t=EPARGNE`

