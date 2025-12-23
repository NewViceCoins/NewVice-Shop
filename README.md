# Boutique de Coins pour FiveM — Checklist de développement

Résumé

Ce dépôt doit contenir un site web permettant aux joueurs d'acheter des "coins" pour leur compte FiveM. Le fichier suivant liste toutes les tâches, API, schémas de base de données, contraintes de sécurité et suggestions de déploiement pour que le bot GitHub ou le développeur implémente la boutique.

Table des matières

- Description du projet
- Exigences fonctionnelles
- Schéma de la base de données
- API (endpoints)
- Frontend — pages et composants
- Backend — routes et logique métier
- Intégration paiements
- Administration
- Sécurité et conformité
- Tests
- Déploiement
- Issues proposées (à créer automatiquement)

Description du projet

Créer une boutique web où un utilisateur peut s'authentifier avec son ID FiveM, consulter son solde de coins, acheter des packs de coins avec des méthodes de paiement (PayPal/Stripe) et voir l'historique des transactions. Après paiement validé, créditer le compte FiveM via l'association id_fivem.

Exigences fonctionnelles (Checklist)

- [ ] Page d'accueil présentant la boutique, packs et call-to-action
- [ ] Authentification via ID FiveM (ou intégration OAuth si disponible)
- [ ] Affichage du solde de coins côté utilisateur
- [ ] Formulaire d'achat avec sélection de pack et méthode de paiement
- [ ] Validation côté serveur des transactions payantes
- [ ] Enregistrement des transactions en base
- [ ] Mise à jour atomique du solde de l'utilisateur
- [ ] Page de confirmation après paiement
- [ ] Notifications UI pour succès/erreur
- [ ] Panel admin pour gérer utilisateurs et transactions
- [ ] Protection CSRF, validation et sanitation des entrées
- [ ] Logs et monitoring des erreurs
- [ ] Déploiement et configuration des variables secrètes

Schéma de la base de données (exemple MySQL)

Tables principales

users
- id (INT PK auto_increment)
- username (VARCHAR)
- email (VARCHAR)
- id_fivem (VARCHAR) -- identifiant unique FiveM
- balance_coins (INT) DEFAULT 0
- created_at (DATETIME)
- updated_at (DATETIME)

transactions
- id (INT PK auto_increment)
- user_id (INT FK -> users.id)
- external_payment_id (VARCHAR) -- id fournie par PayPal/Stripe
- amount_paid_cents (INT)
- currency (VARCHAR)
- coins (INT)
- status (ENUM: pending, completed, failed, refunded)
- metadata (JSON) -- stockage d'infos supplémentaires
- created_at (DATETIME)
- updated_at (DATETIME)

payment_webhooks
- id
- provider (VARCHAR)
- payload (JSON)
- processed (BOOLEAN)
- received_at

API (endpoints suggérés)

Auth & user
- POST /api/auth/login
  - body: { id_fivem }
  - réponse: { user, token }
- GET /api/user/:id/solde
  - auth required
  - réponse: { balance_coins }

Achat
- POST /api/acheter-coins
  - body: { id_utilisateur, pack_id, coins, amount_cents, currency, payment_method }
  - crée une transaction en status "pending" et retourne les informations nécessaires au paiement
- POST /api/paiement/complete
  - callback interne utilisé après confirmation côté paiement
  - vérifie signature et met à jour transaction + balance

Webhooks (externe)
- POST /api/webhook/paypal
- POST /api/webhook/stripe
  - Valider signature, retrouver transaction, changer status -> completed/failed

Frontend — pages et composants

- / (index)
  - Présentation des packs, CTA "Se connecter / Acheter"
- /login
  - Entrée id_fivem et connexion
- /dashboard
  - Affiche solde_coins, historique rapide, bouton "Acheter"
- /acheter
  - Formulaire sélection pack, méthode paiement
- /confirmation
  - Détails achat réussi
- /admin/*
  - Dashboard admin, liste transactions, édition utilisateurs

Backend — logique métier

- Créer transaction atomique: création transaction -> redirection vers provider
- Webhook handler: valider signature -> marquer transaction comme completed -> créditer user (transactional)
- Reconciliation: scheduler qui vérifie transactions en pending > 24h

Intégration paiements

- Recommandé: Stripe (Checkout) pour facilité, PayPal comme alternative
- Utiliser webhooks signés (secret) pour valider paiements
- Ne pas créditer coins avant confirmation webhook et validation côté serveur
- Stocker external_payment_id pour correspondance

Panel Admin

Fonctionnalités:
- Voir liste de transactions (filtrable par statut, date, amount)
- Rechercher utilisateur par id_fivem
- Ajuster solde_coins manuellement (audit trail)
- Annuler / rembourser une transaction (déclenche remboursement provider)

Sécurité & conformité

- Stocker secrets dans variables d'environnement (pas dans le repo)
- CSRF tokens sur forms
- Validation côté serveur + sanitation (prévenir injection SQL et XSS)
- Hash des mots de passe si comptes avec mot de passe (bcrypt)
- TLS obligatoire en production
- Conserver logs d’audit pour actions admin

Tests

- Tests unitaires backend (routes critiques, validation)
- Tests d’intégration pour webhooks Stripe/PayPal (mocks)
- Tests E2E pour parcours utilisateur d’achat

Déploiement

- Préparer fichiers Dockerfile (backend + frontend) ou déployer sur Vercel/Heroku
- Variables d'environnement: DB_URL, STRIPE_SECRET, STRIPE_WEBHOOK_SECRET, PAYPAL_CLIENT_ID, PAYPAL_SECRET
- Configurer domaine et certificats TLS

Issues proposées (exemples à créer)

- Créer la page d'accueil avec UI responsive
- Implémenter l'authentification par id_fivem
- Définir le schéma de la base de données et migrations
- Intégrer Stripe Checkout (backend + frontend)
- Gérer webhooks Stripe et logique de confirmation
- Créer le panel admin basique
- Ajouter tests unitaires pour les endpoints critiques
- Mettre en place CI (lint, tests) et déploiement continu

Format de messages/API exemples

POST /api/acheter-coins
Body: { "id_utilisateur": 123, "pack_id": "pack_1", "coins": 1000, "amount_cents": 499, "currency": "EUR", "payment_method": "stripe" }
Réponse: { "success": true, "checkout_session_url": "https://..." }

GET /api/solde?id_utilisateur=123
Réponse: { "solde_coins": 2500 }

Notes finales

- Priorité: sécurité (validation paiements, webhooks signés) > intégration UX
- Garder les actions critiques en transactions DB pour éviter double crédit
- Prévoir procédure manuelle pour créditer/débiter en cas d'erreur

---

Si tu veux, je peux automatiquement créer les issues listées ci-dessus dans le repo (une issue par tâche). Dis-moi si tu veux que je les crée maintenant et si tu veux des templates d'issue précis (titre, description, labels, assignees).