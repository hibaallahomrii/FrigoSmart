# 🥗 FrigoSmart — Gestion intelligente des aliments

**FrigoSmart** est une application mobile Android conçue pour faciliter la gestion des aliments à domicile, suivre les dates de péremption et réduire le gaspillage alimentaire.

Grâce à une interface intuitive et à des fonctionnalités intelligentes, l'application permet aux utilisateurs de mieux organiser leur réfrigérateur, de gérer leurs produits et de découvrir des recettes adaptées aux ingrédients disponibles.

---

## 📌 Présentation du projet

- **Nom du projet :** FrigoSmart
- **Type :** Application mobile Android
- **Domaine :** Gestion alimentaire et lutte contre le gaspillage
- **Langage de programmation :** Java
- **Interface utilisateur :** XML Views et Material Components
- **Base de données :** SQLite
- **Environnement de développement :** Android Studio
- **Réalisation :** Projet académique en binôme
- **Année universitaire :** 2026–2027

---

## 🎯 Objectifs

FrigoSmart a pour objectifs de :

- Simplifier la gestion des produits alimentaires à domicile.
- Surveiller les dates de péremption des produits.
- Réduire le gaspillage alimentaire.
- Faciliter la préparation des repas.
- Optimiser l'utilisation des ingrédients disponibles.
- Encourager une consommation plus responsable.

---

## ✨ Fonctionnalités principales

### 🏠 1. Tableau de bord
- Consulter un aperçu des produits disponibles.
- Accéder rapidement aux principales fonctionnalités.
- Identifier les produits nécessitant une attention particulière.

### 🥕 2. Gestion de l'inventaire
- Ajouter de nouveaux produits.
- Enregistrer les informations des aliments.
- Organiser les produits selon leurs catégories et emplacements.
- Consulter et gérer les produits enregistrés.

### 📷 3. Scan des codes-barres
- Scanner les codes-barres des produits.
- Récupérer automatiquement les informations disponibles grâce à l'API Open Food Facts.
- Faciliter l'ajout des produits à l'inventaire.

### 🔔 4. Suivi des dates de péremption
- Enregistrer les dates de péremption.
- Identifier les produits proches de leur date limite.
- Recevoir des notifications de rappel avant expiration.

### 🍲 5. Recettes intelligentes
- Découvrir des recettes selon les ingrédients disponibles.
- Consulter les détails des recettes.
- Obtenir des suggestions de recettes générées à l'aide de l'intelligence artificielle.

### 🛒 6. Gestion du panier
- Ajouter des articles à la liste de courses.
- Consulter les articles à acheter.
- Organiser les besoins alimentaires.

### 📅 7. Planification des repas
- Planifier les repas de la semaine.
- Organiser les recettes par jour.
- Faciliter la préparation des repas à l'avance.

### 👤 8. Gestion du profil
- Personnaliser les préférences de l'application.
- Configurer le délai des alertes de péremption.
- Gérer la configuration des fonctionnalités d'intelligence artificielle.

---

## 🛠️ Technologies utilisées

| Technologie | Utilisation |
|---|---|
| Java | Développement de la logique applicative |
| XML | Conception des interfaces |
| Android Studio | Environnement de développement |
| SQLite | Stockage local des données |
| SQLiteOpenHelper | Gestion de la base de données |
| CameraX | Accès à la caméra |
| Google ML Kit | Analyse et lecture des codes-barres |
| Open Food Facts API | Récupération des informations des produits |
| OpenRouter API | Fonctionnalités de recettes assistées par IA |
| Material Components | Composants graphiques Android |

---

## 🏗️ Architecture du projet

Le projet adopte une organisation en plusieurs couches afin de faciliter la maintenance et l'évolution du code.

```text
FrigoSmart/
│
├── app/
│   └── src/main/
│       ├── java/com/frigosmart/app/
│       │   ├── api/          # Services API
│       │   ├── controller/   # Activités et fragments
│       │   ├── database/     # Base de données et DAO
│       │   ├── model/        # Modèles de données
│       │   └── view/         # Adaptateurs
│       │
│       ├── res/
│       │   ├── drawable/     # Ressources graphiques
│       │   ├── layout/       # Interfaces XML
│       │   ├── menu/         # Menus
│       │   └── values/       # Couleurs, textes et thèmes
│       │
│       └── AndroidManifest.xml
│
├── gradle/
├── build.gradle
├── settings.gradle
├── gradle.properties
├── gradlew
└── README.md
```

### Organisation des données

La base de données SQLite est gérée à l'aide de `DatabaseHelper`.

Les principales classes DAO sont :

- `ProduitDao`
- `RecetteDao`
- `PanierDao`
- `PlanningDao`

Les données sont organisées autour des produits, recettes, ingrédients, panier et repas planifiés.

---

## ⚙️ Installation et exécution

### Prérequis

- Android Studio
- JDK compatible avec la configuration du projet
- Android SDK
- Git

### 1. Cloner le dépôt

```bash
git clone https://github.com/hibaallahomrii/FrigoSmart.git
```

### 2. Ouvrir le projet

Ouvrir le dossier `FrigoSmart` dans Android Studio.

### 3. Synchroniser Gradle

Attendre la synchronisation des dépendances Gradle.

### 4. Configurer les services API

Configurer les services externes nécessaires aux fonctionnalités concernées.

Pour les fonctionnalités utilisant OpenRouter, renseigner une clé API personnelle dans le champ prévu dans le profil de l'application.

**Important :** Ne jamais publier une véritable clé API dans le dépôt GitHub.

### 5. Exécuter l'application

- Connecter un appareil Android ou démarrer un émulateur.
- Cliquer sur **Run** dans Android Studio.
- Tester les fonctionnalités de l'application.

---

## 🔐 Sécurité et confidentialité

- Les données de l'application sont stockées localement avec SQLite.
- Les clés API personnelles ne doivent pas être intégrées directement au code source.
- Les services externes nécessitent une connexion Internet.

---

## 👥 Équipe de réalisation

Projet académique réalisé en binôme :

- **Hiba Allahomrii**
- **Amal Mzid**

**Filière :** Licence en Sciences Informatiques  
**Établissement :** Faculté des Sciences de Sfax (FSS)  
**Année universitaire :** 2026–2027

---

## 🚀 Perspectives d'amélioration

Plusieurs améliorations peuvent être envisagées :

- Ajouter des statistiques sur le gaspillage alimentaire évité.
- Améliorer les recommandations personnalisées de recettes.
- Développer le partage de produits encore consommables.
- Ajouter des fonctionnalités de synchronisation et de sauvegarde.
- Enrichir les informations nutritionnelles des produits.

---

## 📄 Licence

Projet académique réalisé dans le cadre de la formation en Licence Sciences Informatiques.
