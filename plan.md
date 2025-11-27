Cahier des charges — Application Flutter
Nom provisoire : PharmEasy / PharmaFinder (à confirmer)
🎯 1️⃣ Objectif du projet

Développer une application mobile multiplateforme (Android & iOS) permettant aux utilisateurs de trouver en temps réel les médicaments disponibles dans les pharmacies à proximité, avec informations de prix, stock, et localisation.

👤 2️⃣ Public cible

Grand public à la recherche de médicaments disponibles rapidement

Pharmacies souhaitant augmenter leur visibilité

Voyageurs ayant besoin de médicaments dans une ville inconnue

📱 3️⃣ Fonctionnalités principales
A. Côté Utilisateur 📍
Fonction	Description
Recherche de médicaments	Via nom commercial ou molécule
Affichage des pharmacies proches	Basé sur la géolocalisation
Détails de disponibilité	Quantité en stock, prix
Carte interactive	Itinéraire via Google Maps / Apple Maps
Filtrage	Pharmacies de garde, horaire, distance
Authentification	E-mail / Google / Apple ID (optionnel)
Historique de recherche	Persistance des dernières recherches
Favoris	Sauvegarde de médicaments ou pharmacies
Demande de réservation	Option pour bloquer un médicament en pharmacie
B. Côté Pharmacie 🏥
Fonction	Description
Tableau de bord	Liste des médicaments en stock
Mise à jour du stock	Manuel ou via import CSV/API interne
Notifications	Alertes de demandes utilisateurs
🧩 4️⃣ Architecture & Technologies
Composant	Technologie
Développement mobile	Flutter (Dart)
Backend	Firebase ou Node.js + PostgreSQL/MySQL
Authentification	Firebase Auth ou OAuth 2.0
Géolocalisation & Maps	Google Maps API
Hébergement Backend	Firebase / AWS / Heroku (à définir)
Notifications push	Firebase Cloud Messaging
📌 5️⃣ Design & UX

Design propre, professionnel, accessible

Composants Material Design (ou Cupertino selon plateforme)

Thème clair/sombre

Icônes médicaux standards

Navigation par onglets ou bottom navigation bar

Écrans à livrer :

Splash Screen

Onboarding (optionnel)

Login / Inscription

Accueil (carte + barre de recherche)

Résultats de recherche

Détails médicament / pharmacie

Favoris

Profil utilisateur

Gestion pharmacie (pour l’application pro)

📡 6️⃣ Données & API
Structures principales :

Pharmacies : nom, adresse, géolocalisation, horaires, contacts

Médicaments : nom, molécule, catégorie, prix

Disponibilités : lien médicament → pharmacie + stock

Possibilité future d’intégrer :

Base officielle des médicaments d’un ministère de la santé

🔐 7️⃣ Sécurité

Accès pharmacies protégé (compte pro vérifié)

Chiffrement des données sensibles

Respect RGPD / Législation locale

🚀 8️⃣ Évolutions futures

Paiement en ligne

Livraison de médicaments

Scan ordonnance

Scan code-barres médicament

IA d’aide à la compréhension (interactions, effets secondaires)

📅 9️⃣ Planning estimatif
Phase	Durée
Conception & Maquettes UI/UX	1–2 semaines
Développement MVP	4–8 semaines
Tests & corrections	1–2 semaines
Mise en production	1 semaine
🧪 10️⃣ Tests & Validation

Tests sur smartphones iOS et Android

Tests de performances de recherche

Tests qualité UI/UX

📦 Livrables

Code source complet Flutter

Backend + Base de données déployée

Documentation d’utilisation

APK / IPA prêtes à publier

Icône & assets graphiques