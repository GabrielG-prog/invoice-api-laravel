# API Laravel 10 — Gestion des Factures

## ⚠️ Statut du projet

Ce projet est **en cours de développement** et **n’est pas encore terminé**.
Les routes, schémas et comportements de l’API peuvent changer au fur et à mesure de l’avancement du développement.

---

Ce projet montre comment construire une API REST avec **Laravel 10** pour gérer des factures utilisateur, en suivant des bonnes pratiques : structure de réponse claire (ressources Laravel), pagination, DTO, authentification token Bearer, et tests via **Postman**.  
L’API est conçue pour être utilisée avec **Wamp** en local.

---

## 📌 Résumé

Cette API permet de :

- Authentifier un utilisateur et générer un **token Bearer** pour sessions API.
- Consulter les factures d’un utilisateur avec pagination.
- Utiliser des **collections de ressources Laravel** pour formater les réponses JSON.
- Centraliser les réponses API avec des classes dédiées.
- Créer de nouvelles factures via des **DTO (Data Transfer Objects)**.
- Tester toutes les routes avec **Postman**.

---

## 🧰 Prérequis

Assure-toi d’avoir :

- PHP >= 8.1
- Composer
- **Wamp** installé et configuré
- MySQL fonctionnel via Wamp
- Postman (ou équivalent pour tester l’API)

---

## 📦 Installation

1. Clone le dépôt :

   ```bash
   git clone https://github.com/GabrielG-prog/invoice-api-laravel.git
   cd ton-projet-factures