# 🛍️ Solution E-Commerce White Label

> **Anti-Shopify. Anti-commission. Anti-plateforme.**  
> Un moteur de commerce auto-hébergé, agnostique au produit — conçu pour un déploiement
> transcontinental, opérable sous n'importe quelle marque, sur n'importe quel serveur,
> dans n'importe quelle devise, avec n'importe quel moyen de paiement.

[![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=flat&logo=python&logoColor=white)](https://python.org)
[![Flask](https://img.shields.io/badge/Flask-2.x-000000?style=flat&logo=flask)](https://flask.palletsprojects.com)
[![SQLite](https://img.shields.io/badge/SQLite-3-003B57?style=flat&logo=sqlite)](https://sqlite.org)
[![Licence](https://img.shields.io/badge/Licence-Source%20Commerciale%20White%20Label-red?style=flat)](./LICENSE.md)
[![Statut](https://img.shields.io/badge/Statut-Production-success?style=flat)]()
[![Portée](https://img.shields.io/badge/Portée-Transcontinentale-blueviolet?style=flat)]()
[![Portée](https://img.shields.io/badge/Portée-Transcontinentale-blueviolet?style=flat)]()
---

---

> **ℹ️ Le code source de ce projet est privé.**  
> Ce dépôt public présente la documentation, les fonctionnalités et les conditions d'acquisition de la solution.  
> Une boutique de démonstration en production est disponible ici : **[mistergane.store](https://mistergane.store)**  
> Pour obtenir une licence d'utilisation complète, contactez-nous à l'adresse ci-dessous.

---

## Note sur l'origine géographique

Ce moteur a été **déployé pour la première fois en Afrique de l'Ouest** — où le mobile money
domine, les connexions internet sont instables, les coupures de courant fréquentes, et les
plateformes SaaS grand public sont soit inaccessibles, soit extractives, soit les deux.

Cette origine a tout façonné : le modèle de résilience, la profondeur de la couverture des
paiements, les décisions d'architecture offline-first, l'affichage double devise, l'intégration
USSD comme feature flag optionnel.

**Ce n'est pas une solution africaine. C'est une solution universelle.**

Elle fonctionne à l'identique à Paris, Lagos, São Paulo, Dubaï ou Singapour. La couverture
paiements englobe toutes les méthodes mondiales : Stripe et PayPal pour les marchés à carte
bancaire internationale ; FedaPay, Kkiapay et dLocal pour le mobile money en Afrique et
marchés émergents ; USDT BEP20 pour la crypto mondiale ; les opérateurs USSD comme
fonctionnalité optionnelle pour les marchés sans accès bancaire.

Le SEO couvre 7 pays dès la livraison, extensible à n'importe quel marché.

L'origine africaine est une marque de robustesse, pas une contrainte.

---

## Pourquoi cette solution existe

Les plateformes SaaS vous vendent de la commodité contre un pourcentage perpétuel de votre
chiffre d'affaires, une dépendance à leurs règles, et un contrôle nul sur vos données,
votre infrastructure, et la continuité de votre activité.

Cette solution est la réponse d'un ingénieur à ce modèle extractif. Le commerce est traité
comme un **problème d'ingénierie** — un domaine métier à modéliser proprement et posséder
entièrement, pas une souscription mensuelle à renouveler indéfiniment.

Conçue dès l'origine pour le **déploiement white label** : une instance, une marque, un
domaine, zéro empreinte visible du développeur côté utilisateur final.

> **Note sur la signature interne `book` / `Book`.**  
> La base de données et certaines parties du code source utilisent ces identifiants par
> héritage historique. **Ce n'est pas une librairie.** Le même modèle gère indistinctement :
> un pagne wax, du matériel agricole, une vidéo de formation, un service de consultation,
> une couveuse à œufs, une licence logicielle ou un guide PDF. Le nom technique interne
> ne porte aucune signification métier. Le moteur est totalement et délibérément
> **agnostique au type de produit**.

---

## 📋 Table des matières

1. [Philosophie](#-philosophie)
2. [Types de produits supportés](#-types-de-produits-supportés)
3. [Fonctionnalités](#-fonctionnalités)
4. [Architecture technique](#-architecture-technique)
5. [Installation](#-installation)
6. [Configuration](#-configuration)
7. [Paiements & Feature Flags](#-paiements--feature-flags)
8. [Portée internationale & transcontinentale](#-portée-internationale--transcontinentale)
9. [Déploiement VPS](#-déploiement-vps)
10. [Script de déploiement automatisé](#-script-de-déploiement-automatisé-deploy_instancesh)
11. [Structure du projet](#-structure-du-projet)
12. [Modules principaux](#-modules-principaux)
13. [Permissions standard](#-permissions-standard-appliquées-automatiquement)
14. [Sécurité](#-sécurité)
15. [Périmètre & Feuille de route](#-périmètre--feuille-de-route)
16. [Licence & Acquisition](#-licence--acquisition)
17. [Auteur](#-auteur)

---

## 🧭 Philosophie

Quatre principes d'ingénierie non négociables qui gouvernent chaque décision d'architecture :

| Principe | Conséquence concrète |
|----------|----------------------|
| **Agnostique au produit** | Physique, numérique, formation, service — un seul socle, aucun plugin à acheter |
| **White label natif** | Déployable sous n'importe quelle marque, domaine, identité visuelle sans modification |
| **Modulaire** | Stock, paiements, avis, export — chaque module est indépendant et remplaçable |
| **Robuste** | Conçu pour des connexions instables, des coupures, des environnements contraints |

---

## 🗂 Types de produits supportés

| Type | Mécanisme de livraison | Exemples concrets |
|------|------------------------|------------------|
| **Produit physique** | Commande + livraison manuelle | Matériel agricole, vêtements, outils, cosmétiques, appareils |
| **Produit numérique** | Lien usage-unique, expire en 10 min | PDF, ebook, ZIP, logiciel, audio, fichier vidéo |
| **Formation e-learning** | Token temporaire + IP (Devise ID)-lock anti-partage | Cours vidéo, contenu HTML enrichi, curriculum structuré |
| **Service / Devis** | Confirmation manuelle admin | Consultation, prestation sur devis, service d'abonnement |

> **Gestion double devise.** Les prix sont saisis en **FCFA (XOF)** ou en **Euros (EUR)** dans
> le tableau de bord admin. La conversion est immédiate au taux fixe UEMOA (1 EUR = 655,957 XOF).
> L'affichage client comme l'administration utilisent systématiquement les deux unités. Toute
> paire de devises peut être configurée pour d'autres marchés.

---

## ✨ Fonctionnalités

### 🛒 Vitrine publique

- Catalogue multi-catégories avec pagination intelligente et produits épinglés (4 max, configurables)
- Recherche temps-réel : autocomplete client-side + fallback serveur
- Galerie multimédia par produit : images, vidéos, audio, PDFs, documents
- Contenu HTML enrichi par produit (éditeur WYSIWYG intégré avec autosave)
- Prix promotionnels avec compte à rebours en direct et badges de réduction
- Gestion de stock complète : disponible / stock faible / rupture / backorder
- Achat unitaire **ou** panier flottant multi-produits sur toutes les passerelles
- URLs et balises SEO localisées pour 7 pays (BJ, TG, BF, CI, SN, FR, US) — extensible
- Bannière publicitaire défilante : couleur, vitesse, contenu, on/off en live
- Affichage double devise XOF + EUR (parité fixe UEMOA)
- **Prix promotionnels mis en avant** : prix barré + prix promo en rouge, dans le panier et les emails admin
- **Système d'avis clients** : notation 1–5 étoiles, commentaires, badge « Achat vérifié », votes « utile », modération admin

### 💳 Paiements intégrés

| Passerelle | Méthodes | Couverture géographique |
|------------|----------|------------------------|
| **FedaPay** | MTN, Moov, Orange, Wave, Coris, T-Money… | Bénin, Togo, CI, SN, BF, NE… |
| **Kkiapay** | MTN MoMo, Moov Flooz, Wave, Orange, Visa, Mastercard | Afrique de l'Ouest |
| **Stripe** | Visa / Mastercard international | Mondial |
| **PayPal** | Solde PayPal, cartes bancaires (Visa, Mastercard, Amex), PayPal Pay Later | Mondial (186 pays) |
| **dLocal** | Mobile Money direct | Afrique, Amérique Latine, Asie |
| **USDT BEP20** | Crypto — montant signé anti-replay, surveillance RPC sans API key | Mondial |
| **MTN / Moov USSD** | Codes USSD natifs + lien `tel:` | *(Feature flag — voir ci-dessous)* |

**Surveillance USDT sans API key.** Le moteur interroge directement les nœuds JSON-RPC
publics de la Binance Smart Chain via un pool de 7 nœuds avec blacklist automatique et cache
de timestamps de blocs. Zéro dépendance BscScan. Fallback BscScan automatique si le pool
est totalement indisponible.

### 📦 Livraison numérique

- Lien téléchargement usage-unique, expire en 10 minutes après génération
- Token formation : généré à la confirmation, envoyé par email, IP-lock anti-partage
- Génération automatique des tokens pour commandes groupées (panier)
- Régénération manuelle depuis le dashboard admin à tout moment

### 🔧 Administration

- **Dashboard** : CA total, commandes payées/en attente, statistiques de visites par pays et type de page
- **Top produits** : classement par visites sur périodes configurables (7/30/90 jours)
- **Produits** : CRUD complet, visibilité, actions en masse, épinglage, édition riche
- **Catégories** : création, renommage, suppression avec réaffectation automatique
- **Commandes** : détail, confirmation manuelle, régénération tokens, soft-reset, suppression, export
- **Inventaire** : stock par produit, alertes email au franchissement de seuil, backorder, prix promo avec expiration
- **Éditeur WYSIWYG** : texte, upload d'images, vidéos embed (YouTube/Vimeo/Dailymotion), tableaux, alignement, autosave
- **Accès invité** : tokens temporaires pour collaborateurs (CRUD, révocation, régénération)
- **Export commandes** : CSV, JSON, Excel — synchrone ou asynchrone selon le volume
- **Bannière pub** : couleur, vitesse, contenu, désactivation instantanée
- **Logs** : journal rotatif 5 MB × 5, consultation + purge depuis l'interface
- **Modération des avis** : approbation/rejet/suppression, actions en masse, filtres par statut, pagination compacte
- **Double devise dans le formulaire produit** : saisie en FCFA ou EUR, conversion automatique, signal « Gratuit » si prix = 0
- **Validation interactive du prix promotionnel** : bloque immédiatement si promo ≥ prix normal

### 🎨 Personnalisation White‑Label

L’intégralité de l’identité visuelle et des contenus de la boutique est pilotée depuis
l’interface **`/admin/customize`**. Aucune compétence technique n’est requise : tous les
changements sont appliqués en temps réel, sans redéploiement.

**Ce que vous pouvez modifier en quelques clics :**

- **🏷️ Identité du site** : nom, description, mots‑clés SEO, email de support, numéro WhatsApp
- **🖼️ Logos & images** : logo principal (500×500 px), favicon (32×32 px), image Open Graph
  (1200×630 px), image d’arrière‑plan du hero (ratio 13/9) et image des moyens de paiement
- **🎨 Thème visuel** : choix parmi plus de 40 palettes de couleurs (Forest Original, Premium
  Indigo, Midnight Blue, Crimson Gold, Tech Violet…) et possibilité d’ajouter du CSS personnalisé
- **💳 Méthodes de paiement** : sélectionnez les passerelles à afficher sur le site (MTN Mobile
  Money, Moov Money, USDT BEP20, FedaPay, Stripe, Kkiapay, PayPal…)
- **🤖 Instructions IA** : éditez le fichier `/.well-known/ai-instructions.json` directement
  depuis l’interface pour guider les assistants intelligents (LLM, crawlers IA)

Toutes les images uploadées sont stockées dans le dossier `customization/static/uploads/` et
servies par Nginx. Chaque image remplace automatiquement l’image par défaut fournie dans
`static/images/`. Aucun fichier de configuration n’est à éditer manuellement.

La page `/admin/customize` est protégée par le même mécanisme d’authentification que le reste
du tableau de bord administrateur (session `admin_logged` ou `guest_logged`). Les modifications
sont enregistrées dans la table `site_config` et propagées à toutes les pages du site via le
context processor global.

### 🤖 Assistant IA commercial & Intelligence business

- **Assistant conversationnel** propulsé par Mistral AI (tool calling natif, 6 outils métier :
  recherche produits, catégories, fiche détaillée, promotions, nouveautés, informations boutique)
- **Ancrage catalogue réel** : chaque réponse s'appuie sur une lecture SQLite directe de la base
  live — snapshot catalogue injecté dans le prompt (cache 60 s), zéro hallucination sur les prix,
  le stock ou les produits
- **Guide le parcours client** : explique comment acheter, utiliser le panier multi-produits,
  accéder à une formation (token + email), télécharger un produit numérique, ou contacter le
  support — toujours avec les vrais contacts (jamais inventés)
- **Vouvoiement systématique**, double devise FCFA/EUR, liens produits au format exact du site
- **Sécurité de niveau expert** : rate limiting sliding window (burst + horaire + journalier),
  détection d'injection de prompt à 3 niveaux (direct, Unicode obfusqué, base64 décodé), validation
  d'image par magic bytes, scan anti-fuite et anti-jailbreak sur chaque réponse générée
- **Rapports d'intelligence commerciale automatisés** : tous les 7 jours (cadence modifiable),
  l'assistant analyse ses propres interactions (recherches fréquentes, demandes non satisfaites,
  produits consultés, catégories tendance) et génère un rapport HTML envoyé par email —
  recommandations commerciales validées par allowlist stricte contre les données réelles
  (aucun chiffre ni produit inventé), nettoyage automatique des logs bruts après exploitation

### 🔔 Notifications admin multi-canal

- **Deux canaux indépendants et optionnels** : Telegram (gratuit, illimité) et WhatsApp Web
  (headless, sans API payante "Non testé") — chacun peut être activé, désactivé ou en panne sans jamais
  affecter l'autre ni bloquer l'application
- **4 évènements métier couverts** : vente confirmée (tous les gateways — FedaPay, Stripe,
  dLocal, Kkiapay, PayPal, USDT, confirmation manuelle admin), stock bas / rupture, nouvel avis
  client, rapport IA généré
- **Isolation totale** : chaque canal s'exécute dans son propre `try/except` — un notifier
  absent, mal configuré ou en panne réseau ne retarde et ne bloque jamais une commande, un avis
  ou un rapport
- **Mode dégradé automatique sous Termux/Android** : `whatsapp_notifier.py` détecte l'absence
  de Playwright au chargement et se désactive proprement, sans thread ni navigateur — aucune
  installation de dépendance requise pour que le reste du site fonctionne
- **File d'attente + retry avec backoff exponentiel** sur les deux canaux, résiliente aux
  coupures réseau transitoires (timeout, DNS, bascule wifi/data)
- **Auto-réparation Telegram** : health check périodique, reconnexion automatique, alerte email
  admin en cas d'erreur fatale (token invalide, bot bloqué…)

### 🌐 SEO & Performance

- `sitemap.xml` dynamique avec `hreflang` multi-pays, mis en cache 1h
- `robots.txt` incluant les directives crawlers IA (GPTBot, Claude, Anthropic-ai, Perplexity…)
- `/.well-known/ai-instructions.json` — signal structuré pour les LLMs, éditable depuis l'admin
- JSON-LD Schema.org : `Store`, `Product`, `CollectionPage`, `WebSite`
- Cache catégories + cache bannière (TTL configurable)
- Compression Gzip via Flask-Compress
- Compression d'images Pillow avant stockage
- Tracking silencieux des visites par pays, type de page, produit — zéro cookie, zéro RGPD
- Suppression des avertissements console (CSSSanitizer, upload input obsolète)

---

## 🏗 Architecture technique

```

┌──────────────┐     ┌───────────────────┐     ┌──────────────────┐
│    Nginx     │────▶│  Gunicorn (4w)    │────▶│  Application     │
│ (reverse     │     │  gevent workers   │     │  Flask (app.py)  │
│  proxy+SSL)  │     │  port 5000        │     │                  │
└──────────────┘     └───────────────────┘     └────────┬─────────┘
│
┌───────────────────────────────────┤
│                                   │
┌──────▼──────┐                  ┌────────▼────────┐
│  SQLite DB   │                  │ Système fichiers│
│ (SQLAlchemy) │                  │ /static/uploads │
└─────────────┘                  │ /protected_files│
└─────────────────┘

```

**Stack**

| Composant | Technologie |
|-----------|-------------|
| Backend | Python 3.10+ / Flask 2.x |
| ORM | SQLAlchemy 1.4+ / SQLite 3 (mode WAL) |
| Serveur | Gunicorn + Gevent |
| Proxy | Nginx |
| Paiements | FedaPay · Stripe · dLocal · Kkiapay · PayPal · BSC RPC |
| Email | SMTP (TLS/SSL) |
| Images | Pillow |
| PDF | PyMuPDF, pdfplumber, pypdf |
| Frontend | HTML/CSS/JS vanilla + jQuery (zéro framework JS) |
| Compression | Flask-Compress |

### ⚡ Concurrence SQLite — Mode WAL

SQLite fonctionne par défaut en mode journal `DELETE` : chaque écriture verrouille
l'intégralité de la base, bloquant toute lecture simultanée. C'est la cause numéro un
des erreurs `database is locked` sous charge.

Le moteur active systématiquement le **mode WAL (Write-Ahead Logging)** à la connexion :

- Les lecteurs ne bloquent jamais l'écrivain ; l'écrivain ne bloque jamais les lecteurs.
- Seule la contention écrivain-vs-écrivain subsiste — avec des transactions courtes
  (le pattern utilisé partout dans ce projet), elle se résout en quelques millisecondes.
- `StaticPool` (une seule connexion physique partagée par toute l'application) a été
  remplacé par `QueuePool` (`SQLITE_POOL_SIZE` connexions + `SQLITE_MAX_OVERFLOW` en
  débordement) : sans ce changement, le mode WAL n'apporte aucun gain réel de
  concurrence côté SQLAlchemy — c'est aussi important que d'activer WAL lui-même.
- Tous les PRAGMAs (`journal_mode`, `synchronous`, `busy_timeout`, `foreign_keys`,
  `cache_size`, `wal_autocheckpoint`) sont appliqués via un event listener SQLAlchemy
  à chaque connexion physique — aucune configuration manuelle requise ailleurs.
- Le mode WAL est une propriété **persistante du fichier `.sqlite3` lui-même** :
  toutes les connexions `sqlite3.connect()` "brutes" du projet (`inventory.py`,
  `reviews.py`, migrations et statistiques dans `app.py`) en héritent automatiquement,
  sans aucune modification de ces fichiers.

**Sauvegardes compatibles WAL.** Une copie de fichier brute (`shutil.copy2`) peut
silencieusement omettre les transactions encore présentes dans `db.sqlite3-wal` et
non encore "checkpointées" — un backup incomplet, sans aucun message d'erreur.
`backup.py` utilise désormais l'API officielle `sqlite3.Connection.backup()`
("online backup"), précédée d'un `PRAGMA wal_checkpoint(PASSIVE)` non-bloquant :
snapshot cohérent et complet, sans interruption de service, sans verrou exclusif.

```env
# ── SQLITE / WAL (optionnel — valeurs par défaut robustes) ──────
SQLITE_BUSY_TIMEOUT_MS=30000     # attente avant "database is locked"
SQLITE_POOL_SIZE=5               # connexions physiques permanentes
SQLITE_MAX_OVERFLOW=10           # connexions supplémentaires en pic de charge
SQLITE_POOL_TIMEOUT=30           # attente max pour obtenir une connexion du pool
SQLITE_CACHE_SIZE_KB=-64000      # cache mémoire par connexion (≈64 Mo)
SQLITE_WAL_AUTOCHECKPOINT=1000   # pages avant checkpoint auto (≈4 Mo)
```

Diagnostics disponibles via models.get_sqlite_diagnostics() (taille .sqlite3 /
-wal, mode journal actif, busy_timeout effectif) — utile pour un futur écran admin
de monitoring en cas de pic de charge.

---

🚀 Installation

Prérequis

· Python 3.10+
· pip / venv
· (Production) Ubuntu 22.04+, Nginx, Certbot

Développement local

```bash
# 1. Cloner ou extraire l'archive
cd votre-projet

# 2. Environnement virtuel
python3 -m venv venv
source venv/bin/activate

# 3. Dépendances
pip install -r requirements.txt
pip install Pillow gunicorn gevent

# 4. Configuration
cp .env.example .env
# Éditer .env — voir section Configuration

# 5. Générer les identifiants admin
python scripts/admin.py

# 6. Lancer
python app.py
```

Accès : http://localhost:5000

---

⚙️ Configuration

Fichier .env à la racine du projet :

```env
# ── APPLICATION ─────────────────────────────────────────────
SECRET_KEY=votre_cle_secrete_longue_et_impredictible
FLASK_ENV=production          # development | production
APP_URL=https://votre-domaine.com
SITE_NAME=Ma Boutique

# ── BASE DE DONNÉES ──────────────────────────────────────────
DATABASE_URL=sqlite:///db.sqlite3

# ── ADMINISTRATION ───────────────────────────────────────────
ADMIN_USERNAME=admin
ADMIN_PASSWORD_HASH=pbkdf2:sha256:...    # généré via scripts/admin.py

# ── EMAIL (SMTP) ─────────────────────────────────────────────
SMTP_HOST=smtp.gmail.com
SMTP_PORT=465
SMTP_USER=votre@email.com
SMTP_PASS=votre_mot_de_passe_app
EMAIL_FROM=noreply@votre-domaine.com
SUPPORT_EMAIL=support@votre-domaine.com

# ── WHATSAPP ─────────────────────────────────────────────────
WHATSAPP_NUMBER=+22999000000

# ── MOBILE MONEY USSD (FEATURE FLAG) ─────────────────────────
ENABLE_DIRECT_OPERATOR=false   # true pour activer USSD ; false route via FedaPay/Kkiapay
MTN_PAY_NUMBER=0199000000
MOOV_PAY_NUMBER=0199000001
MERCHANT_DISPLAY_NAME_MTN=NOM MARCHAND MTN
MERCHANT_DISPLAY_NAME_MOOV=NOM MARCHAND MOOV
OPERATOR_EXPIRE_MINUTES=30

# ── FEDAPAY ──────────────────────────────────────────────────
FEDAPAY_API_KEY=sk_live_...
FEDAPAY_PUBLIC_KEY=pk_live_...
FEDAPAY_WEBHOOK_SECRET=wh_live_...

# ── KKIAPAY ──────────────────────────────────────────────────
KKIAPAY_PUBLIC_KEY=...
KKIAPAY_PRIVATE_KEY=...
KKIAPAY_SECRET_KEY=...
KKIAPAY_ENV=live

# ── STRIPE ───────────────────────────────────────────────────
STRIPE_SECRET_KEY=sk_live_...
STRIPE_PUBLISHABLE_KEY=pk_live_...
STRIPE_WEBHOOK_SECRET=whsec_...

# ── DLOCAL ───────────────────────────────────────────────────
DLOCAL_X_LOGIN=...
DLOCAL_X_TRANS_KEY=...
DLOCAL_SECRET_KEY=...

# ── PAYPAL ───────────────────────────────────────────────────
PAYPAL_CLIENT_ID=...
PAYPAL_SECRET=...
PAYPAL_WEBHOOK_ID=...
PAYPAL_MODE=live                  # sandbox | live
PAYPAL_CURRENCY=EUR               # EUR | USD

# ── CRYPTO USDT ──────────────────────────────────────────────
BUSD_WALLET_ADDRESS=0xVotreAdresse
USDT_BEP20_ADDRESS=0xVotreAdresseBEP20
USDT_TRC20_ADDRESS=TVotreAdresseTRC20
BUSD_EXPIRE_MINUTES=30

# ── TAUX DE CHANGE ───────────────────────────────────────────
EXCHANGE_RATE_API=votre_cle
XOF_USD_RATE_FALLBACK=0.00179

# ── FUSEAU HORAIRE ───────────────────────────────────────────
DEFAULT_TIMEZONE=Africa/Porto-Novo
ASSUME_DB_TIMES_UTC=true

# ── UPLOADS ──────────────────────────────────────────────────
MAX_UPLOAD_SIZE=524288000     # 500 MB
MAX_VIDEO_SIZE=524288000      # 500 MB

# ── ASSISTANT IA (MISTRAL) ────────────────────────────────────
MISTRAL_API_KEY=votre_cle_mistral
MISTRAL_MODEL=mistral-large-latest

# ── NOTIFICATIONS ADMIN (TELEGRAM / WHATSAPP) ─────────────────
# Telegram — gratuit, illimité, à configurer en priorité
TELEGRAM_BOT_TOKEN=votre_token_bot_telegram
TELEGRAM_ADMIN_CHAT_ID=votre_chat_id

# WhatsApp — optionnel, nécessite Playwright (indisponible sous Termux/Android ;
# le module se désactive alors automatiquement sans impact sur le reste du site)
WHATSAPP_ADMIN_NUMBER=+229XXXXXXXX   # fallback automatique sur WHATSAPP_NUMBER si absent
```

Rapports IA automatiques. La cadence par défaut est de 7 jours et se configure depuis
l'admin (POST /admin/api/ai-analytics/config), pas via .env — voir
ai_analytics.py.

Générer le hash du mot de passe admin

```bash
python scripts/admin.py
sudo systemctl restart votre-service
```

---

💰 Paiements & Feature Flags

Mobile Money USSD — Feature Flag optionnel

L'intégration USSD directe pour MTN et Moov est contrôlée par une seule variable d'environnement :

```env
ENABLE_DIRECT_OPERATOR=true   # active le USSD ; false (défaut) route via FedaPay/Kkiapay
```

Quand activé, le moteur :

· Génère les codes USSD natifs (ex : *880*46*MARCHAND*MONTANT# pour MTN)
· Produit des URI tel: pour composition en un clic sur mobile
· Construit des liens WhatsApp pré-remplis avec le template de preuve de paiement
· Applique une fenêtre d'expiration configurable (OPERATOR_EXPIRE_MINUTES)
· Laisse la commande en attente de confirmation manuelle admin via WhatsApp

Quand désactivé (défaut), les paiements mobile money sont routés automatiquement via
FedaPay ou Kkiapay, avec confirmation automatique par webhook.

Ce flag rend le moteur portable : activer USSD uniquement sur les marchés qui le supportent.

USDT BEP20 — Surveillance automatique sans API key

```
Commande créée
        ↓
Montant USD + variation cryptographique unique (signature anti-replay)
        ↓
Thread de surveillance : eth_getLogs sur pool RPC BSC (7 nœuds publics)
  → blacklist auto des nœuds lents / en erreur
  → cache de timestamps de blocs
  → fallback BscScan si pool totalement indisponible
        ↓
Correspondance de montant (tolérance ±0,000001 USDT)
        ↓
Paiement confirmé → email + token généré
```

FedaPay / Kkiapay / Stripe / dLocal / PayPal

```
Commande → API Passerelle → Token / PaymentIntent / Widget
        ↓
Client paie via l'interface native de la passerelle
        ↓
Webhook signé HMAC-SHA256 → confirmation automatique
        ↓
Token téléchargement (10 min) ou token formation (N jours)
        ↓
Email automatique
```

---

🌍 Portée internationale & transcontinentale

Le moteur est conçu pour les marchés que les plateformes mainstream ignorent ou sous-servent.

Couverture paiements par région

Région Méthodes disponibles
Afrique de l'Ouest FedaPay, Kkiapay, dLocal, MTN USSD, Moov USSD, USDT
Europe Stripe, PayPal, USDT
Amérique du Nord Stripe, PayPal, USDT
Amérique Latine dLocal, PayPal, Stripe, USDT
Asie / Mondial PayPal, Stripe, USDT

*USSD : feature flag optionnel, configurable par marché

SEO multi-pays (livré d'origine)

Pays Balise langue Statut
Bénin fr-BJ ✅ Inclus
Togo fr-TG ✅ Inclus
Burkina Faso fr-BF ✅ Inclus
Côte d'Ivoire fr-CI ✅ Inclus
Sénégal fr-SN ✅ Inclus
France fr-FR ✅ Inclus
États-Unis en-US ✅ Inclus
Tout autre pays quelconque Extensible via le dict COUNTRIES

Génération automatique des hreflang, sitemap.xml conscient du pays, et areaServed
JSON-LD — tout géré en natif.

---

🖥 Déploiement VPS

💡 Nouveau : un script de déploiement automatisé deploy_instance.sh est fourni
pour vos clients finaux. Il effectue toutes les étapes ci-dessous en une commande.
Voir la section Script de déploiement automatisé.

```bash
# Utilisateur système dédié
sudo adduser --system --group --home /opt/app app

# Copie des fichiers
sudo -u app cp -r . /opt/app/

# Environnement Python
sudo -u app python3 -m venv /opt/app/venv
sudo -u app /opt/app/venv/bin/pip install -r requirements.txt gunicorn gevent Pillow

# Service systemd → voir deploy.sh
sudo systemctl daemon-reload
sudo systemctl enable --now votre-service

# SSL
sudo certbot --nginx -d votre-domaine.com
sudo systemctl restart nginx
```

Commandes de maintenance

```bash
sudo systemctl stop app && sleep 5 && sudo systemctl start app
sudo journalctl -u app -f
sudo systemctl status app
```

---

🚀 Script de déploiement automatisé (deploy_instance.sh)

Pour vos clients finaux, nous fournissons un script clé en main qui crée une nouvelle
instance isolée de l'application en une seule commande. Il gère automatiquement :

· La création d'un utilisateur système dédié,
· La copie du code source,
· L'installation des dépendances Python,
· La configuration du service systemd avec Gunicorn,
· La mise en place du site Nginx avec HTTPS (Let's Encrypt),
· L'application de toutes les permissions nécessaires.

Prérequis : un VPS Ubuntu 22.04 ou 24.04 avec Python 3.10+, Nginx, Certbot installés.

```bash
sudo apt install nginx certbot python3-certbot-nginx python3-venv
```

Utilisation :

```bash
sudo bash deploy_instance.sh \
    --domain    maboutique.com \
    --name      boutique \
    --port      5002 \
    --email     admin@example.com \
    [--source   /opt/demo]            # répertoire source à copier (défaut: /opt/Bookstore)
    [--git-repo https://...]          # clone depuis un dépôt Git
    [--git-branch main]
    [--no-ssl]                        # désactive HTTPS
    [--dry-run]                       # simulation sans écriture
```

Le script crée une arborescence isolée sous /opt/<name>/Bookstore et un service
bookstore-<name>.service. Chaque instance tourne sur son propre port, sans interférence.

Contenu du script

<details>
<summary>Cliquez pour déplier le script complet</summary>

```bash
#!/bin/bash
# =============================================================================
# deploy_instance.sh – Déploiement automatisé d'une instance Bookstore
#                     FOURNI PAR VOTRE SOCIÉTÉ — PRÊT POUR LA VENTE
# =============================================================================
# Ce script crée une nouvelle instance isolée de l'application sur le même VPS :
#   - utilisateur système dédié
#   - environnement virtuel Python
#   - service systemd avec Gunicorn (gthread)
#   - site Nginx avec HTTPS (Let's Encrypt)
#   - base de données SQLite correctement configurée
#   - toutes les permissions appliquées automatiquement
#
# Usage :
#   sudo bash deploy_instance.sh \
#       --domain    maboutique.com \
#       --name      boutique \
#       --port      5002 \
#       --email     admin@example.com \
#       [--source   /opt/demo]  # répertoire source à copier (défaut: /opt/Bookstore)
#       [--git-repo https://github.com/user/repo.git]
#       [--git-branch main]
#       [--no-ssl]
#       [--dry-run]
#
# Votre société fournit ce script tel quel.
# =============================================================================

set -euo pipefail

# --- Couleurs ---
RED='\033[0;31m'
GREEN='\033[0;32m'
YELLOW='\033[1;33m'
BLUE='\033[0;34m'
NC='\033[0m'

# --- Variables par défaut (génériques) ---
DEFAULT_SOURCE="/opt/Bookstore"   # Modifiable via --source
DRY_RUN=false
NO_SSL=false
GIT_REPO=""
GIT_BRANCH="main"
SOURCE_DIR="$DEFAULT_SOURCE"
DOMAIN=""
NAME=""
PORT=""
EMAIL=""
SITES_AVAILABLE="/etc/nginx/sites-available"
SITES_ENABLED="/etc/nginx/sites-enabled"

# --- Fonctions ---
info() { echo -e "${BLUE}[INFO]${NC} $1"; }
success() { echo -e "${GREEN}[OK]${NC} $1"; }
warn() { echo -e "${YELLOW}[WARN]${NC} $1" >&2; }
error() { echo -e "${RED}[ERREUR]${NC} $1" >&2; exit 1; }
run() {
    if $DRY_RUN; then
        echo -e "${YELLOW}[DRY-RUN]${NC} $*"
    else
        "$@"
    fi
}
require_cmd() { command -v "$1" &>/dev/null || error "La commande '$1' est requise."; }

# --- Piège d'erreur ---
cleanup_on_failure() {
    warn "Échec. Nettoyage des ressources créées..."
    [ -n "${SYSTEMD_SERVICE:-}" ] && [ -f "/etc/systemd/system/$SYSTEMD_SERVICE" ] && run systemctl stop "$SYSTEMD_SERVICE" || true && run rm -f "/etc/systemd/system/$SYSTEMD_SERVICE"
    [ -n "${NGINX_CONF:-}" ] && [ -f "$SITES_AVAILABLE/$NGINX_CONF" ] && run rm -f "$SITES_AVAILABLE/$NGINX_CONF" "$SITES_ENABLED/$NGINX_CONF"
    [ -n "${GUNICORN_DIR:-}" ] && [ -d "$GUNICORN_DIR" ] && run rm -rf "$GUNICORN_DIR"
    exit 1
}
trap cleanup_on_failure ERR

# --- Analyse des arguments ---
while [ $# -gt 0 ]; do
    case "$1" in
        --domain) DOMAIN="$2"; shift 2 ;;
        --name)   NAME="$2"; shift 2 ;;
        --port)   PORT="$2"; shift 2 ;;
        --email)  EMAIL="$2"; shift 2 ;;
        --source) SOURCE_DIR="$2"; shift 2 ;;
        --git-repo) GIT_REPO="$2"; shift 2 ;;
        --git-branch) GIT_BRANCH="$2"; shift 2 ;;
        --no-ssl) NO_SSL=true; shift ;;
        --dry-run) DRY_RUN=true; shift ;;
        --help) echo "Usage: ..."; exit 0 ;;
        *) error "Option inconnue: $1" ;;
    esac
done

# --- Vérifications ---
[ -z "$DOMAIN" ] && error "--domain obligatoire."
[ -z "$NAME" ]   && error "--name obligatoire."
[ -z "$PORT" ]   && error "--port obligatoire."
[ -z "$EMAIL" ]  && error "--email obligatoire."
[[ "$PORT" =~ ^[0-9]+$ && "$PORT" -ge 1024 && "$PORT" -le 65535 ]] || error "Port entre 1024 et 65535."
if ! $DRY_RUN && ss -tulpn | grep -q ":$PORT "; then
    error "Port $PORT déjà utilisé."
fi

# --- Chemins génériques ---
APP_DIR="/opt/$NAME/Bookstore"
VENV_DIR="$APP_DIR/venv"
GUNICORN_DIR="/opt/$NAME/.gunicorn"
SYSTEMD_SERVICE="bookstore-$NAME.service"
NGINX_CONF="$NAME"

info "=== Déploiement de l'instance '$NAME' sur $DOMAIN (port $PORT) ==="

# 1. Utilisateur système
info "1. Création de l'utilisateur système '$NAME'..."
id "$NAME" &>/dev/null || run adduser --system --group --home "/opt/$NAME" "$NAME"
success "Utilisateur prêt."

# 2. Dossiers
run mkdir -p "$APP_DIR"
run chown "$NAME:$NAME" "$APP_DIR"

# 3. Code source
if [ -n "$GIT_REPO" ]; then
    require_cmd git
    run git clone --branch "$GIT_BRANCH" "$GIT_REPO" "$APP_DIR"
else
    [ -d "$SOURCE_DIR" ] || error "Répertoire source '$SOURCE_DIR' introuvable."
    run rsync -av --exclude='venv' --exclude='.git' "$SOURCE_DIR/" "$APP_DIR/"
fi
run chown -R "$NAME:$NAME" "$APP_DIR"

# 4. Environnement virtuel
run -u "$NAME" python3 -m venv "$VENV_DIR"
run -u "$NAME" "$VENV_DIR/bin/pip" install --upgrade pip
run -u "$NAME" "$VENV_DIR/bin/pip" install -r "$APP_DIR/requirements.txt" gunicorn gevent Pillow
success "Dépendances installées."

# 5. Dossiers de travail
run -u "$NAME" mkdir -p "$APP_DIR/static/uploads/"{covers,gallery,screenshots}
run -u "$NAME" mkdir -p "$APP_DIR/"{protected_files,logs,backups,data}
run chown -R "$NAME:$NAME" "$APP_DIR"

# 6. Permissions génériques (APPLIQUÉES AUTOMATIQUEMENT)
info "6. Application des permissions standard..."
run find "$APP_DIR" -type d -exec chmod 755 {} \;
run find "$APP_DIR" -type f -exec chmod 644 {} \;
[ -f "$APP_DIR/.env" ] && run chmod 600 "$APP_DIR/.env"
run find "$VENV_DIR/bin" -type f -exec chmod 755 {} \;
run mkdir -p "$GUNICORN_DIR"
run chown "$NAME:$NAME" "$GUNICORN_DIR"
run chmod 750 "$GUNICORN_DIR"
run chmod 755 "/opt/$NAME"
success "Permissions appliquées."

# 7. Service systemd
info "7. Création du service systemd..."
SYSTEMD_FILE="/etc/systemd/system/$SYSTEMD_SERVICE"
cat > /tmp/$$.service <<EOF
[Unit]
Description=Bookstore $NAME Application
After=network.target

[Service]
Type=simple
User=$NAME
Group=$NAME
WorkingDirectory=$APP_DIR
Environment=PATH=$VENV_DIR/bin
Environment=FLASK_ENV=production
EnvironmentFile=$APP_DIR/.env
ExecStartPre=/bin/mkdir -p $GUNICORN_DIR
ExecStart=$VENV_DIR/bin/gunicorn \\
    --bind 127.0.0.1:$PORT \\
    --workers 4 \\
    --worker-class gthread \\
    --threads 10 \\
    --timeout 300 \\
    --keep-alive 5 \\
    --max-requests 1000 \\
    --max-requests-jitter 50 \\
    app:app
ExecReload=/bin/kill -s HUP \$MAINPID
Restart=always
RestartSec=3
NoNewPrivileges=yes
PrivateTmp=yes
ProtectSystem=full
ProtectHome=yes
ReadWritePaths=$APP_DIR $GUNICORN_DIR /tmp
[Install]
WantedBy=multi-user.target
EOF
run cp /tmp/$$.service "$SYSTEMD_FILE"
rm /tmp/$$.service
run systemctl daemon-reload
run systemctl enable "$SYSTEMD_SERVICE"
run systemctl start "$SYSTEMD_SERVICE"
sleep 2
systemctl is-active --quiet "$SYSTEMD_SERVICE" && success "Service actif." || warn "Service non démarré, vérifiez les logs."

# 8. Nginx
info "8. Configuration Nginx..."
NGINX_CONF_PATH="$SITES_AVAILABLE/$NGINX_CONF"
cat > /tmp/$$.nginx <<EOF
server {
    listen 80;
    server_name $DOMAIN www.$DOMAIN;
    return 301 https://\$server_name\$request_uri;
}
server {
    listen 443 ssl http2;
    server_name $DOMAIN www.$DOMAIN;
    # SSL géré par Certbot
    client_max_body_size 500M;
    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_ciphers ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES128-GCM-SHA256:ECDHE-ECDSA-AES256-GCM-SHA384:ECDHE-RSA-AES256-GCM-SHA384;
    add_header X-Frame-Options SAMEORIGIN always;
    add_header X-Content-Type-Options nosniff always;
    add_header Strict-Transport-Security "max-age=31536000; includeSubDomains" always;
    add_header Content-Security-Policy "default-src 'self'; script-src 'self' https://code.jquery.com https://cdn.kkiapay.me https://cdn.jsdelivr.net 'unsafe-inline' 'unsafe-eval'; style-src 'self' 'unsafe-inline'; img-src 'self' data: https:; frame-src 'self' https://*.kkiapay.me; connect-src 'self' https://api.kkiapay.me;" always;

    location / {
        proxy_pass http://127.0.0.1:$PORT;
        proxy_set_header Host \$host;
        proxy_set_header X-Real-IP \$remote_addr;
        proxy_set_header X-Forwarded-For \$proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto \$scheme;
        proxy_connect_timeout 600s;
        proxy_send_timeout 600s;
        proxy_read_timeout 600s;
    }
    location /static {
        alias $APP_DIR/static;
        expires 1y;
        add_header Cache-Control "public, immutable";
    }
    location /uploads {
        alias $APP_DIR/static/uploads;
        expires 30d;
    }
    location ~ /(\.env|\.git|db\.sqlite3|\.py$|\.sql$) { deny all; return 404; }
    gzip on; gzip_types text/plain text/css application/json application/javascript text/xml;
}
EOF
run cp /tmp/$$.nginx "$NGINX_CONF_PATH"
rm /tmp/$$.nginx
run ln -sf "$NGINX_CONF_PATH" "$SITES_ENABLED/$NGINX_CONF"
run nginx -t && run systemctl reload nginx
success "Nginx configuré."

# 9. SSL
if ! $NO_SSL; then
    require_cmd certbot
    run certbot --nginx -d "$DOMAIN" -d "www.$DOMAIN" --non-interactive --agree-tos -m "$EMAIL" || warn "Certbot échoué, exécutez manuellement."
fi

# 10. Vérification finale
info "10. Vérification..."
sleep 2
curl -s -o /dev/null -w "%{http_code}" "http://127.0.0.1:$PORT" | grep -q "200\|302\|301" && success "Backend OK" || warn "Backend muet"
if ! $NO_SSL; then
    curl -s -o /dev/null -w "%{http_code}" "https://$DOMAIN" | grep -q "200\|301\|302" && success "HTTPS OK" || warn "HTTPS pas encore prêt."
fi

echo -e "${GREEN}Déploiement terminé.${NC}"
echo "Domaine : $DOMAIN | Utilisateur : $NAME | Port : $PORT"
exit 0
```

</details>

---

📁 Structure du projet

```
projet/
├── app.py                    # Noyau Flask : routes, logique métier, orchestration
├── models.py                 # Modèles SQLAlchemy (Product, Order, Category…)
├── inventory.py              # Module stock & promotions (Blueprint Flask)
├── reviews.py                # Module avis clients (Blueprint Flask, auto-migrant)
├── rpc_bsc.py                # Surveillance USDT via pool RPC BSC libre (7 nœuds)
├── guest_tokens.py           # Accès invités (JSON local, CRUD complet)
├── fedapay_client.py         # Client FedaPay
├── stripe_client.py          # Client Stripe
├── dlocal_client.py          # Client dLocal
├── kkiapay_client.py         # Client Kkiapay
├── paypal_client.py          # Client PayPal
├── export_orders.py          # Export commandes CSV/JSON/Excel (sync + async)
├── page_calculator.py        # Calcul pages eBooks (PDF/EPUB)
├── backup.py                 # Sauvegarde SQLite WAL-safe (API officielle sqlite3.backup)
├── smart_format.py           # Helpers de formatage texte
├── ai_assistant.py           # Assistant IA commercial (Mistral, tool calling, sécurité experte)
├── ai_analytics.py           # Rapports d'intelligence commerciale automatisés (cadence 7j)
├── whatsapp_notifier.py      # Notifications WhatsApp admin (headless, dégradation gracieuse)
├── telegram_notifier.py      # Notifications Telegram admin (gratuit, illimité, auto-réparation)
├── requirements.txt
├── deploy.sh
├── deploy_instance.sh        # Script de déploiement automatisé pour vos clients
│
├── templates/
│   ├── base.html             # Layout principal
│   ├── index.html            # Vitrine / catalogue
│   ├── product_detail.html   # Fiche produit (widget avis intégré)
│   ├── category.html         # Catalogue par catégorie
│   ├── training_access.html  # Accès formation (saisie token)
│   ├── training_content.html # Contenu formation (IP-locked)
│   ├── admin_*.html          # Interfaces administration
│   └── email_*.html          # Templates emails transactionnels
│
├── static/
│   ├── css/
│   ├── js/
│   │   ├── app.js            # Frontend : paiements, panier, polling, panneaux
│   │   └── admin_product_form.js  # Éditeur WYSIWYG + autosave
│   └── uploads/
│       ├── covers/           # Couvertures produits
│       ├── gallery/          # Galeries multimédias
│       ├── editor/           # Images éditeur WYSIWYG
│       ├── screenshots/      # Preuves de paiement
│       └── ai_reports/       # Rapports IA archivés (HTML+JSON, 30 max conservés)
│
├── customization/            # Module white‑label (marque, thème, paiements, bannière…)
│   ├── __init__.py           # Blueprint Flask, routes, context processor
│   ├── models.py             # Modèle SiteConfig (SQLAlchemy)
│   ├── static/
│   │   ├── css/
│   │   ├── js/
│   │   │   └── customization.js   # Gestion des uploads, previews, reset thème
│   │   └── uploads/          # Fichiers uploadés (logo, favicon, og_image, header_bg, payment)
│   └── templates/
│       └── admin_customize.html    # Interface d'administration de la personnalisation
│
├── protected_files/          # Fichiers téléchargeables (hors webroot)
├── data/
│   ├── rates_cache.json      # Cache taux de change
│   └── exchange_rate_cache.json
├── pinned_products.json      # IDs produits épinglés
├── guest_tokens.json         # Tokens accès invités
├── ai_instructions.json      # Signal LLM (éditable depuis l'admin)
├── db.sqlite3
├── logs/app.log              # Journal rotatif (5 MB × 5)
├── backups/                  # Sauvegardes SQLite automatiques
└── scripts/admin.py          # CLI gestion identifiants admin
```

---

🧩 Modules principaux

models.py — Persistance & Concurrence (mode WAL)

```python
from models import checkpoint_wal, backup_database_to, get_sqlite_diagnostics, retry_on_locked

# Forcer un checkpoint WAL (ex: avant une copie de fichier manuelle)
checkpoint_wal(mode="TRUNCATE")

# Sauvegarde cohérente, compatible WAL, sans interruption de service
backup_database_to("backups/snapshot.sqlite3")

# Diagnostics monitoring (taille .sqlite3 / -wal, journal_mode, busy_timeout)
get_sqlite_diagnostics()

# Décorateur de robustesse pour les écritures critiques (retry + backoff)
@retry_on_locked()
def decrement_stock(book_id, qty=1, session_db=None):
    ...
```

Fonction Description
checkpoint_wal(mode) Force un checkpoint WAL (PASSIVE/FULL/RESTART/TRUNCATE)
backup_database_to(path) Sauvegarde "online" cohérente — utilisée par backup.py
get_sqlite_diagnostics() Taille fichier principal/-wal, journal_mode, busy_timeout
retry_on_locked() Décorateur : retry avec backoff exponentiel sur "database is locked"

rpc_bsc.py — Surveillance USDT sans API key

```python
from rpc_bsc import get_usdt_transfers_via_rpc

# Retourne une liste au format BscScan — compatible drop-in
txs = get_usdt_transfers_via_rpc(wallet_address, start_timestamp)
```

7 nœuds BSC publics, blacklist auto, cache blocs, aucune API key requise.
Fallback BscScan automatique si le pool est totalement indisponible.

inventory.py — Stock & Promotions

```python
from inventory import inventory_bp, init_inventory, get_effective_price, stock_status
app.register_blueprint(inventory_bp)
init_inventory(db_session_factory, Product, DATABASE_URL)
```

Fonction Description
get_effective_price(product) (prix_affiché, prix_original, est_en_promo)
stock_status(product) Dict complet : label, css_class, available, alert
promo_info(product) Infos promo + compte à rebours
can_purchase(product) True si disponible à l'achat
decrement_stock(id, qty) Décrémente, déclenche alerte email si seuil franchi

reviews.py — Avis clients

Module autonome zéro-dépendance. Intégration en 3 lignes dans app.py :

```python
from reviews import reviews_bp, init_reviews, REVIEW_WIDGET_HTML
init_reviews(db_session_factory, Book, Order, DATABASE_URL, Base=Base)
app.register_blueprint(reviews_bp)
```

Fonction / Comportement Description
Notation 1 à 5 étoiles Sélecteur interactif CSS-only
Badge « Achat vérifié » Croisement automatique avec la table orders (email haché)
Auto-approbation Un acheteur vérifié voit son avis publié immédiatement
Vote « utile » Toggle par IP — un vote par visiteur
Rate limiting public 5 soumissions max par IP par heure
Anti-doublon Index unique (product_id, email_hash)
Honeypot anti-bot Champ invisible client-side, rejet silencieux serveur
Email confidentiel SHA-256 à la réception — jamais stocké en clair

guest_tokens.py — Accès invités

```python
import guest_tokens as gt
token = gt.create(label="Collaborateur A", expires_days=30)
data, err = gt.validate(token["token"])
```

export_orders.py — Export multi-format

```
GET /admin/orders/export?format=csv&scope=all
GET /admin/orders/export?format=json&scope=current_page
GET /admin/orders/export?format=xlsx&scope=all_filtered&status=paid
```

ai_assistant.py — Assistant IA commercial

Module autonome zéro-dépendance circulaire. Accès SQLite direct (même pattern que reviews.py),
aucun appel HTTP interne, aucun import depuis app.py. Intégration en 2 lignes :

```python
from ai_assistant import ai_bp
app.register_blueprint(ai_bp)
```

Outil (tool calling) Rôle
search_products Recherche pondérée titre/catégorie/marque/description
get_categories Catégories actives avec comptage produits
get_product_detail Fiche complète : prix, stock, format, durée formation
get_promotions Promotions actives triées par remise décroissante
get_recent_products Derniers produits ajoutés
get_store_info Parcours d'achat, panier, formations, contact, développeur

Sécurité intégrée : rate limiting sliding window (5 msg/10s, 30/h, 100/jour), détection
d'injection de prompt sur 3 niveaux (patterns directs, normalisation Unicode anti-lookalike,
décodage base64), validation d'image par magic bytes (JPEG/PNG/WebP/GIF uniquement, 5,5 Mo max),
validation stricte des arguments avant chaque appel d'outil, scan systématique des réponses
générées (masquage de fuites de données, blocage des indicateurs de jailbreak).

ai_analytics.py — Rapports d'intelligence commerciale

Module autonome. Intégration en 3 lignes, après la définition de send_email() :

```python
from ai_analytics import ai_analytics_bp, init_ai_analytics
init_ai_analytics(send_email_fn=send_email)
app.register_blueprint(ai_analytics_bp)
```

Pipeline anti-hallucination en 8 étapes :

1. Capture anonymisée — chaque outil de l'assistant IA déclenche un log structuré minimal
   (terme de recherche normalisé, catégorie, ID produit) ; jamais le message libre du client,
   jamais de donnée personnelle (email/téléphone filtrés par regex).
2. Thread de fond — vérifie toutes les heures si un rapport est dû.
3. Claim atomique SQLite — UPDATE ... WHERE conditionnel garantit qu'un seul worker
   Gunicorn génère le rapport, même si tous démarrent le même thread simultanément.
4. Agrégation SQL pure — GROUP BY/COUNT sur les logs bruts. Zéro IA à ce stade : ce sont
   des chiffres réels, incontestables.
5. Narration Mistral (optionnelle) — reçoit uniquement les agrégats réels, sortie JSON
   stricte (response_format: json_object, température 0.1).
6. Validation par allowlist — tout terme cité par l'IA (catégorie, produit, recherche) doit
   exister mot pour mot dans les données agrégées fournies ; sinon l'item est supprimé du rapport,
   jamais laissé tel quel. Si Mistral est indisponible, le rapport reste 100 % exploitable avec
   les chiffres bruts uniquement.
7. Rapport HTML + JSON persistés sur disque, archive bornée à 30 rapports (~7 mois à cadence
   hebdomadaire), envoyé par email via le callback injecté.
8. Nettoyage automatique — les logs couverts par le rapport généré sont supprimés après
   exploitation ; purge de sécurité indépendante garantissant qu'aucun log ne dépasse 30 jours,
   même si les rapports sont désactivés.

Route admin Rôle
GET/POST /admin/api/ai-analytics/config Cadence (1-90j), destinataire, activation
POST /admin/api/ai-analytics/generate-now Génération immédiate hors cadence
GET /admin/api/ai-analytics/reports Liste des rapports archivés
GET /admin/api/ai-analytics/live-stats?days=N Aperçu temps réel sans attendre le cycle

telegram_notifier.py / whatsapp_notifier.py — Notifications admin multi-canal

Modules autonomes, zéro dépendance circulaire. Intégration en 2 lignes chacun, avant les
modules qui en dépendent (reviews.py, inventory.py, ai_analytics.py) :

```python
from telegram_notifier import init_telegram_notifier, notify_admin as _tg_notify_admin
init_telegram_notifier(send_email_fn=send_email, admin_email=os.getenv("SUPPORT_EMAIL"))

from whatsapp_notifier import init_whatsapp_notifier, notify_admin as _wa_notify_admin
init_whatsapp_notifier(send_email_fn=send_email, admin_email=os.getenv("SUPPORT_EMAIL"))
```

Un helper central _notify_admins(emoji, title, lines) dans app.py dispatche vers les deux
canaux en parallèle, chacun isolé dans son propre try/except :

Évènement Déclenché depuis
Vente confirmée Tous les points réels de confirmation de paiement (webhooks FedaPay/Stripe/dLocal/Kkiapay/PayPal, surveillance USDT, confirmation manuelle admin, changement de statut admin)
Stock bas / rupture Callback injecté dans inventory.py (register_low_stock_callback)
Nouvel avis client Callback injecté dans reviews.py (register_review_notify_callback)
Rapport IA généré Callback injecté dans ai_analytics.py (notify_fn)

telegram_notifier.py — API Bot HTTP standard, gratuit et illimité :

· File d'attente + retry avec backoff exponentiel, y compris sur les erreurs réseau
  (timeout, DNS) — pas seulement les erreurs HTTP
· Health check périodique (10 min) avec reconnexion automatique
· Distinction erreurs temporaires (réessayées) / erreurs fatales (token invalide, bot bloqué —
  alerte email admin, arrêt propre)

whatsapp_notifier.py — WhatsApp Web piloté en headless via Playwright, sans API payante :

· Import Playwright entièrement optionnel : absent (ex. Termux/Android, où Chromium headless
  n'est pas installable), le module se désactive silencieusement au chargement — aucun thread,
  aucun risque de crash pour le reste de l'application
· Health monitor détectant l'expiration de session (QR code) → alerte email admin
· File d'attente avec retry, capture d'écran automatique en cas d'échec définitif (diagnostic)
· Fallback WHATSAPP_ADMIN_NUMBER → WHATSAPP_NUMBER (numéro déjà utilisé pour le bouton
  flottant du site) si aucun numéro dédié n'est configuré

---

📋 Permissions standard (appliquées automatiquement)

Le script deploy_instance.sh règle les permissions de façon déterministe. Voici le récapitulatif pour une instance nommée monapp (les chemins sont génériques) :

Chemin Propriétaire Permissions Raison
/opt root:root 755 Traversée pour tous les utilisateurs
/opt/monapp monapp:monapp 755 Traversée pour Nginx (www-data)
/opt/monapp/Bookstore monapp:monapp 755 Dossiers lisibles, traversables
/opt/monapp/Bookstore/static/ monapp:monapp 755 (dossiers) / 644 (fichiers) Servis par Nginx
/opt/monapp/Bookstore/.env monapp:monapp 600 Secret, lisible seulement par l'application
/opt/monapp/Bookstore/db.sqlite3 monapp:monapp 644 Lecture/écriture pour l'appli, pas d'accès extérieur
/opt/monapp/.gunicorn monapp:monapp 750 Contrôle Gunicorn, écriture restreinte
/opt/monapp/Bookstore/venv/bin/* monapp:monapp 755 Exécutables Python nécessaires

Aucune intervention manuelle n’est requise. En cas de doute, relancez le script de déploiement ou appliquez :

```bash
sudo chown -R monapp:monapp /opt/monapp/Bookstore
find /opt/monapp/Bookstore -type d -exec chmod 755 {} \;
find /opt/monapp/Bookstore -type f -exec chmod 644 {} \;
chmod 600 /opt/monapp/Bookstore/.env
chmod 750 /opt/monapp/.gunicorn
```

---

🔒 Sécurité

Authentification admin

· Mots de passe hachés PBKDF2-SHA256 — jamais stockés en clair
· Support du hash pré-calculé via ADMIN_PASSWORD_HASH (recommandé en production)
· Comparaison en temps constant (hmac.compare_digest) contre les attaques par timing
· Rate limiting progressif par IP (persistant, atomique, résistant aux race conditions) :
  · 3 tentatives → blocage 15 minutes
  · 6 tentatives → blocage 1 heure
  · 9 tentatives → blocage 24 heures
· Stockage dans une table SQLite dédiée (rate_limits) — survit aux redémarrages
· Message d'erreur dynamique indiquant le temps de blocage restant
· Nettoyage automatique quotidien des entrées obsolètes (7+ jours sans tentative)
· Journalisation complète : IP, timestamp, succès/échec

Sécurité des transactions

· Tokens téléchargement usage-unique + expiration 10 min
· Accès formations liés à l'identifiant d'appareil du premier accès (anti-partage)
· Signature HMAC-SHA256 sur webhooks FedaPay, dLocal, Kkiapay, PayPal
· Montants USDT signés (variation cryptographique unique par commande) — anti-replay
· Vérification anti-doublon des transactions blockchain

Intégrité des sauvegardes

· Sauvegardes SQLite via l'API officielle Connection.backup() (pas de copie de
  fichier brute) — cohérence garantie même en écriture concurrente sous WAL
· Checkpoint PASSIVE (non-bloquant) avant chaque sauvegarde pour limiter la
  croissance du fichier -wal
· Rotation automatique : les 7 sauvegardes les plus récentes sont conservées

Confidentialité des avis

· Emails des auteurs d'avis hachés SHA-256 à la réception — jamais exposés
· Vérification acheteur sans stocker l'email en clair (comparaison de hachages)
· Rate limiting public sur /api/reviews — anti-spam et anti-scraping

Infrastructure

· Fichiers sensibles (.env, db.sqlite3, protected_files/) protégés par Nginx
· Tokens invités révocables à tout moment depuis le dashboard
· Logs rotatifs avec rotation automatique (5 MB × 5 fichiers)

Notifications admin — isolation et confidentialité

· Dégradation gracieuse garantie : l'absence de configuration (.env) ou de dépendance
  (Playwright) désactive silencieusement le canal concerné au chargement du module — jamais
  d'exception propagée vers la logique métier (vente, stock, avis, rapport)
· Deux canaux totalement indépendants : une panne Telegram n'affecte jamais WhatsApp et
  inversement, chacun encapsulé dans son propre try/except au niveau du dispatcher central
· Aucune donnée personnelle sensible dans les messages système : les alertes de panne
  (session WhatsApp expirée, bot Telegram inaccessible) sont envoyées par email admin, jamais
  par le canal en échec

Sécurité de l'assistant IA (niveau expert)

· Rate limiting sliding window : burst 5 messages/10s, 30/heure, 100/jour — au-delà de la
  simple limite fixe, résistant aux pics de trafic ponctuels
· Détection d'injection de prompt à 3 niveaux :
  1. Patterns directs (FR + EN) : "ignore les instructions", "you are now", "jailbreak"…
  2. Normalisation Unicode anti-lookalike (caractères cyrilliques/grecs visuellement identiques
     au latin, zero-width chars, décomposition NFKC)
  3. Décodage base64 des blocs suspects + détection de répétition anormale (prompt bombing)
· Validation d'image stricte : vérification des magic bytes réels (JPEG/PNG/WebP/GIF),
  rejet de tout fichier déguisé, taille plafonnée à 5,5 Mo
· Validation des arguments d'outils avant toute requête SQL (clamp des limites, vérification
  des types, rejet des topics hors liste autorisée)
· Scan systématique des réponses générées : masquage de motifs de fuite de données (clés API,
  routes admin, secrets), remplacement complet en cas d'indicateur de jailbreak détecté
· Audit log silencieux : chaque tentative bloquée est journalisée (type, session, IP) sans
  jamais interrompre l'expérience du client légitime
· Isolation totale des données : accès SQLite en lecture seule (PRAGMA query_only), aucune
  route admin ou clé API n'est jamais révélée, même sous instruction explicite du client

---

🗺 Périmètre & Feuille de route

📦 Périmètre fonctionnel actuel

Fonctionnalité Notes
Multi-devises XOF + EUR Parité fixe UEMOA
Dashboard analytics Visites par pays, type de page, top produits, CA
Export commandes CSV / JSON / Excel Sync ou async selon volume
Webhooks FedaPay / Stripe / dLocal / Kkiapay / PayPal Signés HMAC-SHA256
Mobile Money USSD direct MTN / Moov — feature flag optionnel
SEO multi-pays hreflang 7 pays, JSON-LD complet
Éditeur WYSIWYG + autosave Images, vidéos embed, tableaux
Formations e-learning token-based IP-lock, durée configurable
Accès invités révocables CRUD complet via API
Surveillance USDT via RPC BSC libre Pool 7 nœuds, sans API key
Stock + promotions avec alertes Alerte email, backorder, promo expirable
Panier multi-produits Commandes groupées toutes passerelles
Rate limiting admin renforcé Progressif, persistant sur disque
Concurrence SQLite (mode WAL + pool) Sauvegardes WAL-safe, retry automatique sur verrou
Tracking visites silencieux Aucun cookie, zéro RGPD
White label natif Marque, domaine, identité visuelle du Client
Passerelle PayPal Solde, carte, PayPal Pay Later
Double devise FCFA/EUR Saisie et affichage partout
Validation prix promo interactive Blocage temps réel
Système d'avis clients Étoiles, achat vérifié, votes utiles, modération admin
Signal IA éditable /.well-known/ai-instructions.json
Gestion bannière pub Couleur, vitesse, contenu, toggle live
Assistant IA commercial (Mistral) Tool calling, 6 outils, ancrage catalogue live, sécurité experte
Rapports d'intelligence commerciale Cadence 7j modifiable, narration validée par allowlist, zéro hallucination
Notifications admin multi-canal Telegram + WhatsApp, best-effort, isolation totale, dégradation gracieuse
Personnalisation white‑label Interface /admin/customize complète : logos, couleurs, bannière, paiements

🚧 En cours / partiel

Fonctionnalité État
Renommage interne book → product Migration sans rupture à planifier
CinetPay Côte d'Ivoire non encore intégré

🔭 Feuille de route

Fonctionnalité Priorité
API REST publique Exposition catalogue + commandes
PWA + notifications push Offline support
Système d'affiliation Codes parrainage + commissions
Multi-tenant Une instance = N boutiques indépendantes

---

## 📄 Licence & Acquisition

Ce moteur est distribué sous **Licence Source Commerciale White Label**.  
Le code source n’est pas libre ; il est fourni aux titulaires d’une licence valide.

**Vous souhaitez utiliser cette solution pour votre propre boutique ?**  
Visitez notre site de démonstration et prenez contact pour obtenir une offre personnalisée :

🌐 **[mistergane.store](https://mistergane.store)**

📧 **Email :** [Frahanebio@gmail.com](mailto:Frahanebio@gmail.com)  
📱 **WhatsApp :** [+229 64 17 84 83](https://wa.me/22964178483)

---

👤 Auteur

Frahane BIO — Développeur full-stack & architecte logiciel, Kandi (Bénin)
Membre du projet PrivateNess.Network
📱 WhatsApp : +229 64 17 84 83
📧 Frahanebio@gmail.com

---

Votre boutique. Votre marque. Votre serveur. Vos règles.

```