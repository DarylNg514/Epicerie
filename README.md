# Épicerie en ligne (ASP.NET MVC)

Application web de commerce en ligne pour une petite épicerie qui collabore avec des fermes locales et vend des produits bio. Les clients peuvent parcourir les produits, gérer un panier et passer une commande. Le personnel dispose d'un espace d'administration pour suivre les commandes et gérer le catalogue.

Projet réalisé dans le cadre d'un laboratoire sur l'architecture MVC (420-TW2-TT).

## Fonctionnalités

**Côté client**

- Catalogue de produits réparti en quatre catégories : produits laitiers, viandes, boulangerie, fruits et légumes.
- Pour chaque produit : nom, image, description et prix.
- Panier : ajouter, supprimer, modifier les quantités et afficher le résumé.
- Commande et paiement par PayPal.

**Côté administration**

- Voir les commandes des clients.
- Ajouter, modifier et supprimer des produits et des catégories.
- Gestion des langues : français, anglais, et possibilité d'ajouter d'autres langues ou dialectes locaux.
- Accès protégé à l'espace d'administration.

## Technologies

- ASP.NET MVC
- Entity Framework
- SQL Server
- PayPal (paiement)

## Architecture

Le projet suit le patron MVC :

- **Modèles :** produits, catégories, panier, commandes, clients.
- **Vues :** accueil, catégorie, panier, paiement, confirmation.
- **Contrôleurs :** gestion du catalogue, du panier et des commandes.

## Remarque

Ce projet a été réalisé dans un cadre scolaire à partir d'un scénario fictif.
