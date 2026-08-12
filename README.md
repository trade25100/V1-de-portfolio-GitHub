# 🚀 V1 de Portfolio GitHub — TodoList

> **Objectif :** construire une première version professionnelle de mon portfolio GitHub avec un projet complet, documenté, testé et déployé en ligne.

L'objectif de cette V1 est simple :

**Un GitHub propre + 1 projet complet + documentation + démo en ligne + README professionnel.**

Cette V1 servira de base pour une **V2 plus ambitieuse** avec davantage de fonctionnalités et plusieurs projets.

---

## 🗺️ Plan de la V1

| Étape | Objectif                       | Statut |
| ----- | ------------------------------ | ------ |
| 1     | Préparer l'environnement       | ⬜      |
| 2     | Créer le projet                | ⬜      |
| 3     | Développer les fonctionnalités | ⬜      |
| 4     | Ajouter la documentation       | ⬜      |
| 5     | Nettoyer le code               | ⬜      |
| 6     | Créer le README                | ⬜      |
| 7     | Mettre sur GitHub              | ⬜      |
| 8     | Mettre en ligne                | ⬜      |
| 9     | Finaliser le profil GitHub     | ⬜      |

---

# 1. 🛠️ Préparer l'environnement

## Outils nécessaires

* Git (Vérifier si Git est déjà installé git --version )
* JDK 17 ou 21
* IntelliJ IDEA ou VS Code
* Maven
* MySQL ou PostgreSQL
* Compte GitHub

## Stack technique recommandée

| Technologie     | Utilisation         |
| --------------- | ------------------- |
| Java 21         | Langage             |
| Spring Boot     | Backend             |
| Spring Data JPA | Persistence         |
| MySQL           | Base de données     |
| Maven           | Gestion du projet   |
| Git             | Versioning          |
| GitHub          | Hébergement du code |

> Pour la V1, React n'est pas obligatoire. L'objectif principal est de terminer rapidement un projet propre et fonctionnel.

---

# 2. 📦 Créer le projet

## Nom du projet

**TodoList**

TodoList est une application permettant de créer, consulter, modifier et supprimer des tâches.

## Fonctionnalités principales de la V1

### CRUD

* [ ] Créer une tâche
* [ ] Afficher les tâches
* [ ] Consulter une tâche
* [ ] Modifier une tâche
* [ ] Supprimer une tâche

### Fonctionnalités complémentaires

À développer après le CRUD :

* [ ] Filtrer les tâches
* [ ] Rechercher une tâche
* [ ] Modifier le statut d'une tâche

> **Priorité :** terminer le CRUD avant d'ajouter les fonctionnalités complémentaires.

---

# 3. 🏗️ Construire l'application

## Architecture

```text
src/main/java
└── com.example.todolist
    ├── controller
    │   └── TaskController
    │
    ├── service
    │   └── TaskService
    │
    ├── repository
    │   └── TaskRepository
    │
    ├── entity
    │   └── Task
    │
    └── TodoListApplication
```

## Architecture applicative

```text
Utilisateur
     │
     ▼
Controller
     │
     ▼
Service
     │
     ▼
Repository
     │
     ▼
Database
```

Cette séparation permet de respecter une architecture claire et de séparer les responsabilités entre les différentes couches de l'application.

---

# 4. 🗄️ Base de données

Pour la V1, une seule entité principale est nécessaire :

## Task

```text
Task
────────────────────
id
title
description
status
createdAt
updatedAt
```

## Statuts

```text
TODO
IN_PROGRESS
DONE
```

L'objectif est de rester simple pour la V1.

> Une seule table `Task` suffit pour commencer.

---

# 5. 🔌 API REST

L'application doit exposer les endpoints suivants :

| Méthode | Endpoint          | Description                 |
| ------- | ----------------- | --------------------------- |
| GET     | `/api/tasks`      | Récupérer toutes les tâches |
| GET     | `/api/tasks/{id}` | Récupérer une tâche         |
| POST    | `/api/tasks`      | Créer une tâche             |
| PUT     | `/api/tasks/{id}` | Modifier une tâche          |
| DELETE  | `/api/tasks/{id}` | Supprimer une tâche         |

## Exemple

### GET

```http
GET /api/tasks
```

### POST

```http
POST /api/tasks
Content-Type: application/json
```

```json
{
  "title": "Préparer mon portfolio",
  "description": "Créer une première version de mon portfolio GitHub",
  "status": "TODO"
}
```

### PUT

```http
PUT /api/tasks/1
```

### DELETE

```http
DELETE /api/tasks/1
```

Les endpoints seront testés avec **Postman** ou **Insomnia**.

---

# 6. 🎨 Interface utilisateur

Pour la V1, l'interface doit rester simple, claire et responsive.

```text
┌─────────────────────────────────────┐
│              TodoList               │
│                                     │
│  [ Nouvelle tâche ]                 │
│                                     │
│  🔍 Rechercher...                   │
│                                     │
│  ┌───────────────────────────────┐  │
│  │ Acheter du lait               │  │
│  │ À faire                       │  │
│  │ Modifier   Supprimer          │  │
│  └───────────────────────────────┘  │
│                                     │
└─────────────────────────────────────┘
```

### Principes

* Interface simple
* Responsive
* Navigation claire
* Boutons compréhensibles
* Messages d'erreur explicites

> **Principe :** propre > complexe.

---

# 7. 📚 Documentation

La documentation est une partie importante du portfolio.

Créer le dossier :

```text
docs/
├── expressions-besoins.pdf
├── specifications-fonctionnelles.pdf
├── specifications-techniques.pdf
└── architecture.png
```

## Expressions des besoins

Le document doit présenter :

1. Contexte
2. Problématique
3. Objectifs
4. Utilisateurs
5. Besoins fonctionnels
6. Besoins non fonctionnels

## Spécifications fonctionnelles

Exemples :

```text
SF01 - Créer une tâche
SF02 - Consulter une tâche
SF03 - Modifier une tâche
SF04 - Supprimer une tâche
SF05 - Filtrer les tâches
SF06 - Rechercher une tâche
SF07 - Modifier le statut d'une tâche
```

## Spécifications techniques

```text
Backend
   ↓
Spring Boot

Persistence
   ↓
Spring Data JPA

Database
   ↓
MySQL

Build
   ↓
Maven

Versioning
   ↓
Git / GitHub
```

---

# 8. 📝 Commits Git

Les commits doivent être explicites et suivre une convention claire.

## À éviter

```text
commit 1
commit 2
test
final
final2
final-final
```

## Exemple de commits professionnels

```text
feat: initialize Spring Boot project

feat: create Task entity

feat: implement Task repository

feat: implement Task service

feat: implement Task CRUD endpoints

feat: add task validation

feat: add task filtering

feat: add web interface

docs: add functional specifications

docs: add technical specifications

docs: update README
```

L'historique Git doit permettre de comprendre progressivement la construction du projet.

---

# 9. 📖 Documentation du projet

| Document                                                                   | Réalisation              | Date |
| -------------------------------------------------------------------------- | ------------------------ | ---- |
| [📄 Expressions des besoins](docs/expressions-besoins.pdf)                 | CRUD Task                | 2026 |
| [📄 Spécifications fonctionnelles](docs/specifications-fonctionnelles.pdf) | CRUD Task                | 2026 |
| [📄 Spécifications techniques](docs/specifications-techniques.pdf)         | Architecture             | 2026 |
| [🖼️ Architecture](docs/architecture.png)                                  | Architecture applicative | 2026 |

---

# 10. 🧪 Tests

Les fonctionnalités principales doivent être testées avant le déploiement.

## Tests fonctionnels

* [ ] Création d'une tâche
* [ ] Consultation des tâches
* [ ] Consultation d'une tâche par ID
* [ ] Modification d'une tâche
* [ ] Suppression d'une tâche
* [ ] Filtrage des tâches
* [ ] Recherche d'une tâche

## Tests API

Tester les endpoints avec Postman ou Insomnia.

## Tests automatisés

Objectif :

* [ ] Tests du service
* [ ] Tests du repository
* [ ] Tests du controller

---

# 11. 🧹 Nettoyage du projet

Avant de publier le projet :

* [ ] Supprimer le code inutilisé
* [ ] Supprimer les fichiers temporaires
* [ ] Vérifier les noms des classes
* [ ] Vérifier les noms des méthodes
* [ ] Vérifier les commentaires
* [ ] Vérifier les exceptions
* [ ] Vérifier la validation des données
* [ ] Vérifier le README
* [ ] Vérifier le `.gitignore`
* [ ] Vérifier qu'aucun mot de passe ou secret n'est présent

## Fichiers à ne pas envoyer sur GitHub

```text
target/
.idea/
*.iml
.env
```

---

# 12. ☁️ Publier sur GitHub

Créer un repository :

```text
TodoList
```

Puis initialiser Git :

```bash
git init
git add .
git commit -m "feat: initialize TodoList project"
git branch -M main
git remote add origin TON_REPOSITORY
git push -u origin main
```

Le repository doit contenir :

```text
TodoList/
│
├── src/
├── docs/
├── README.md
├── pom.xml
└── .gitignore
```

---

# 13. 🌐 Mettre le projet en ligne

Objectif de la V1 :

```text
GitHub
   │
   ├── Code
   ├── README
   ├── Documentation
   └── Historique Git
          │
          ▼
      Déploiement
          │
          ▼
    Application Web
```

Ajouter dans le README :

> 🌐 **Live Demo:** https://ton-projet.example

Le parcours idéal pour un recruteur :

```text
GitHub
   ↓
README
   ↓
Documentation
   ↓
Live Demo
   ↓
Application
```

---

# 14. 📸 Screenshots

Ajouter plusieurs captures d'écran dans le README.

Exemple :

```text
docs/
├── screenshot-home.png
├── screenshot-create-task.png
├── screenshot-task-list.png
└── screenshot-dashboard.png
```

## Application

### 🏠 Accueil

![TodoList - Accueil](docs/screenshot-home.png)

### 📋 Liste des tâches

![TodoList - Liste des tâches](docs/screenshot-task-list.png)

### ➕ Création d'une tâche

![TodoList - Création d'une tâche](docs/screenshot-create-task.png)

---

# 15. 👨‍💻 Profil GitHub

Le profil GitHub doit présenter clairement le profil de développeur.

```text
Mohamed
Backend Developer

Java | Spring Boot | SQL | Git

Featured Projects

⭐ TodoList
⭐ Projet 2
⭐ Projet 3
```

L'objectif n'est pas d'avoir beaucoup de repositories.

> **1 projet propre et complet vaut mieux que 10 projets abandonnés.**

---

# 🎯 Objectif final de la V1

```text
                    TON GITHUB
                         │
                         ▼
                  ┌─────────────┐
                  │   TodoList  │
                  └──────┬──────┘
                         │
           ┌─────────────┼─────────────┐
           ▼             ▼             ▼
         Code          README     Documentation
           │             │             │
           ▼             ▼             ▼
      Spring Boot    Screenshots       PDF
      REST API       Architecture      Specs
      MySQL          Installation      Besoins
           │
           ▼
       Démo en ligne
```

---

# 🏁 Ordre de réalisation

## Aujourd'hui

* [ ] Installer/vérifier Java
* [ ] Installer/vérifier IntelliJ IDEA
* [ ] Installer/vérifier Git
* [ ] Créer `TodoList`
* [ ] Créer le projet Spring Boot
* [ ] Créer l'entité `Task`
* [ ] Connecter MySQL
* [ ] Implémenter `GET /api/tasks`
* [ ] Implémenter `POST /api/tasks`
* [ ] Implémenter `PUT /api/tasks/{id}`
* [ ] Implémenter `DELETE /api/tasks/{id}`

## Ensuite

* [ ] Créer l'interface
* [ ] Ajouter la validation
* [ ] Ajouter la recherche
* [ ] Ajouter les filtres
* [ ] Ajouter les tests
* [ ] Créer la documentation
* [ ] Ajouter les screenshots
* [ ] Finaliser le README
* [ ] Publier sur GitHub
* [ ] Déployer l'application
* [ ] Finaliser le profil GitHub

---

# 🚀 V1 — Definition of Done

La V1 sera considérée comme terminée lorsque :

* [ ] Le CRUD fonctionne
* [ ] La base de données fonctionne
* [ ] L'API REST fonctionne
* [ ] L'interface fonctionne
* [ ] Les validations sont présentes
* [ ] Les tests principaux passent
* [ ] La documentation est disponible
* [ ] Les screenshots sont ajoutés
* [ ] Le README est complet
* [ ] Le repository GitHub est propre
* [ ] L'application est accessible en ligne
* [ ] Le profil GitHub présente le projet

---

## 💡 Évolution V2

Après avoir terminé cette V1, les évolutions possibles sont :

* 🔐 Authentification / inscription
* 👤 Gestion des utilisateurs
* 🏷️ Catégories et tags
* 📅 Dates d'échéance
* 🔔 Notifications
* 📊 Dashboard
* 🔎 Recherche avancée
* 🧪 Couverture de tests plus importante
* 🐳 Docker
* ⚙️ CI/CD
* ☁️ Déploiement cloud
* ⚛️ Frontend React
* 📱 Interface mobile responsive

> **Priorité actuelle : terminer la V1 avant de commencer la V2.**
