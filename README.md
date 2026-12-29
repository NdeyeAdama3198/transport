# TransPort - Application de Transport en Commun

Application web pour faciliter les déplacements en transports en commun.

## 🚀 Installation

### Prérequis
- MAMP (ou XAMPP/WAMP)
- PHP 7.4 ou supérieur
- MySQL 5.7 ou supérieur
- Navigateur web moderne

### Étapes d'installation

1. **Cloner ou télécharger le projet** dans le dossier `htdocs` de MAMP

2. **Configurer la base de données**
   - Ouvrir phpMyAdmin (http://localhost/phpmyadmin)
   - Créer une nouvelle base de données nommée `transport_db`
   - Importer le fichier `database/schema.sql`

3. **Configurer la connexion**
   - Modifier le fichier `config/database.php` avec vos identifiants MySQL

4. **Démarrer MAMP**
   - Lancer Apache et MySQL
   - Accéder à l'application via : http://localhost/transport/

## 📁 Structure du projet

```
transport/
├── assets/          # Ressources (CSS, JS, images)
├── config/          # Configuration (base de données)
├── includes/        # Fichiers PHP réutilisables
├── pages/           # Pages principales
├── api/             # Endpoints API
└── database/        # Scripts SQL
```

## 🛠️ Technologies utilisées

- **Frontend :** HTML5, CSS3, Bootstrap 5, JavaScript
- **Backend :** PHP 7.4+
- **Base de données :** MySQL
- **Cartes :** Leaflet.js + OpenStreetMap

## 👤 Auteur

Projet de fin d'étude - Développement Web

# transport
