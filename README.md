# 📱 Swifty Companion

## Présentation

**Swifty Companion** est un projet d’initiation au développement d’applications mobiles.  
L’objectif est de créer une application mobile capable de récupérer et d’afficher les informations des étudiants de **42** en utilisant l’**API 42** et le système d’authentification **OAuth2**.

Ce projet permet de se familiariser avec :
- le développement mobile,
- l’utilisation d’API REST,
- l’authentification OAuth2,
- la gestion d’erreurs,
- et la conception d’interfaces adaptatives.

---

## Objectifs du projet

- Développer une application mobile fonctionnelle
- Consommer l’API officielle de 42
- Gérer l’authentification via **Intra OAuth2**
- Afficher proprement les données utilisateurs
- Concevoir une interface responsive et moderne

---

## Technologies utilisées

> À adapter selon notre choix

- Langage : `Swift` / `Dart` / `Kotlin` / `Java`
- Framework : `Flutter` / `SwiftUI` / `UIKit`
- IDE : `Android Studio` / `Xcode`
- API : **42 API (v2)**
- Authentification : **OAuth2**
- Gestion des variables sensibles : `.env`

---

## Fonctionnalités obligatoires

### Vue 1 – Recherche
- Champ de recherche par **login**
- Lancement de la requête vers l’API 42
- Gestion des erreurs :
  - login introuvable
  - erreur réseau
  - token invalide / expiré

### Vue 2 – Profil utilisateur
Affichage des informations suivantes :
- Photo de profil
- Login
- Email
- Téléphone
- Niveau
- Localisation
- Wallet
- Évaluations

### Compétences
- Liste des skills
- Niveau associé
- Pourcentage de maîtrise

### Projets
- Liste des projets réalisés
- Projets validés **et échoués**

### Navigation
- Possibilité de revenir à la vue de recherche

### Interface
- Layout moderne et adaptatif
- Compatible avec différentes tailles d’écran

---

## Authentification & Sécurité

- Utilisation obligatoire de **Intra OAuth2**
- Ne pas générer un token à chaque requête
- Les informations sensibles doivent être stockées dans un fichier `.env`
- Le fichier `.env` doit être ignoré par git

Exemple :
```bash
API_UID=xxxxxxxx
API_SECRET=xxxxxxxx
API_REDIRECT_URI=xxxxxxxx
