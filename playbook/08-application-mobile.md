# Architecture application mobile

## Story
- En tant que product manager mobile, je veux des user stories pour linterface client et le suivi en temps réel.
- Critère dacceptation : écrans, flux, API, notifications et sécurité définis.

---

## 1. Écrans (Screens)

### 1.1 Écran dAuthentification
| Élément | Description |
|---------|-------------|
| Login email/mot de passe | Champ email, mot de passe, bouton "Se connecter" |
| Inscription | Nom, email, téléphone, mot de passe, confirmation mot de passe |
| 2FA (TOTP) | Code à 6 chiffres envoyé par email ou SMS |
| Mot de passe oublié | Flux de reset par email |

### 1.2 Dashboard Principal
| Élément | Description |
|---------|-------------|
| En-tête | Logo app, notifications (badge), menu hamburger |
| Carte interactive | Map centrée sur la position utilisateur avec zone de service |
| Bouton principale | "Demander une collecte" (FAB - Floating Action Button) |
| Statut mission en cours | Card si une collecte est active (camion + drones) |
| Résumé rapide | Dernière collecte, prochaine collecte programmée |

### 1.3 Écran de Demande de Collecte
| Élément | Description |
|---------|-------------|
| Sélection zone | Map + zone de collecte visualisée, curseur de zone |
| Type de déchets | Catégorie (ménager, recyclage, encombrant, dangereux) |
| Photo déchets | Upload photo facultatif (caméra ou galerie) |
| Date/horaire | Date picker, créneau horaire disponible |
| Instructions spéciales | Champ texte libre |
| Récapitulatif + confirmation | Récap avant validation, prix estimé |

### 1.4 Écran Suivi Temps Réel (Tracking)
| Élément | Description |
|---------|-------------|
| Carte temps réel | Position truck + drones en temps réel (WebSocket) |
| Timeline mission | Étapes : validée → en route → arrivée → collecte → terminée |
| Indicateur ETA | Temps estimé darrivée du camion |
| Zone de service | Périmètre visualisé sur la carte |
| Bouton interaction | "Signaler un problème", "Mettre en pause" |

### 1.5 Écran Historique et Rapports
| Élément | Description |
|---------|-------------|
| Liste historique | Filtre par date, type, statut |
| Détail mission | Date, heure, zone, photos avant/après, coût |
| Export PDF | Rapport de collecte |
| Statistiques | Graphiques (volume, fréquence, économies CO2) |

### 1.6 Écran Alertes et Incidents
| Élément | Description |
|---------|-------------|
| Liste alerts | Notifications actives et historiques |
| Détail incident | Cause, action prise, compensation éventuelle |
| Signaler un problème | Formulaire avec catégorie, description, photos |

### 1.7 Écran Profil et Sécurité
| Élément | Description |
|---------|-------------|
| Infos personnelles | Nom, email, téléphone, adresse |
| Paramètres notification | Push, email, SMS (toggle) |
| Méthodes de paiement | Cartes enregistrées, Stripe/Adyen |
| Sécurité | Changer mot de passe, activer 2FA, appareil(s) connectés |
| Abonnement | Plan actuel,升级, historique factures |
| Support | FAQ, contacter support, langue |

---

## 2. Flux Utilisateur

### 2.1 Flux Authentification
```
[Écran Login] → Email/Mot de passe → [Vérification BDD]
    ↓
[Si 2FA activé] → [Écran TOTP] → Code 6 chiffres → [Token JWT]
    ↓
[Redirect Dashboard]
```

### 2.2 Flux Demande de Collecte
```
[Dashboard] → [FAB "Demander collecte"] → [Sélection zone sur map]
    ↓
[Choisir type déchets] → [Ajouter photo(s)] → [Choisir créneau]
    ↓
[Récapitulatif] → [Confirmer] → [Paiement si prélèvement]
    ↓
[Écran Tracking] → Mission créée, notification envoyée
```

### 2.3 Flux Suivi Mission
```
[Tracking] → WebSocket connect → [Réception positions temps réel]
    ↓
[Timeline mise à jour auto] → ETA update
    ↓
[Arrivée camion] → Notification push "Camion arrivals"
    ↓
[Fin collecte] → [Notation optionnelle] → [Retour Dashboard]
```

### 2.4 Flux Interactions
```
[Tracking] → Bouton "Signaler problème" → [Formulaire incident]
    ↓
[Soumission] → [Notification équipe support] → [ ACK utilisateur]
```

### 2.5 Flux Paiement
```
[Demande collecte] → [Récapitulatif] → [Choisir moyen paiement]
    ↓
[Stripe Elements / Adyen SDK] → [Collecte paiement]
    ↓
[Confirmation] → [Reçu par email]
```

---

## 3. API Consommées

### 3.1 Authentication
| Endpoint | Méthode | Description |
|----------|---------|-------------|
| `/api/v1/auth/login` | POST | Connexion email/mot de passe |
| `/api/v1/auth/register` | POST | Inscription utilisateur |
| `/api/v1/auth/verify-2fa` | POST | Validation code TOTP |
| `/api/v1/auth/refresh-token` | POST | Renouvellement JWT |
| `/api/v1/auth/forgot-password` | POST | Demande reset mot de passe |

### 3.2 Missions
| Endpoint | Méthode | Description |
|----------|---------|-------------|
| `/api/v1/missions` | GET | Liste des missions utilisateur |
| `/api/v1/missions` | POST | Créer une nouvelle demande |
| `/api/v1/missions/{id}` | GET | Détail dune mission |
| `/api/v1/missions/{id}/cancel` | POST | Annuler une mission |

### 3.3 Tracking Temps Réel
| Endpoint | Méthode | Description |
|----------|---------|-------------|
| `/api/v1/tracking/{missionId}` | GET | Position actuelle truck/drones |
| `WebSocket /ws/tracking` | WS | Stream positions temps réel |

### 3.4 Status et Données
| Endpoint | Méthode | Description |
|----------|---------|-------------|
| `/api/v1/status` | GET | État global du service |
| `/api/v1/zones` | GET | Zones de service disponibles |
| `/api/v1/slots` | GET | Créneaux horaires disponibles |
| `/api/v1/pricing` | GET | Tarifs par type zone/déchets |

### 3.5 Alertes
| Endpoint | Méthode | Description |
|----------|---------|-------------|
| `/api/v1/alerts` | GET | Liste des alertes/incidents |
| `/api/v1/alerts` | POST | Signaler un incident |
| `/api/v1/alerts/{id}` | GET | Détail dune alerte |

### 3.6 Profil et Paiements
| Endpoint | Méthode | Description |
|----------|---------|-------------|
| `/api/v1/profile` | GET/PUT | Infos utilisateur |
| `/api/v1/payments/methods` | GET/POST/DELETE | Moyens de paiement |
| `/api/v1/payments/intent` | POST | Créer intent de paiement |
| `/api/v1/payments/history` | GET | Historique transactions |
| `/api/v1/subscription` | GET/POST | Abonnement utilisateur |

---

## 4. Notifications Push

### 4.1 Types de Notifications
| Événement | Trigger | Contenu | Action |
|-----------|----------|---------|--------|
| Mission confirmée | POST /missions | "Votre collecte est prévue pour [date] à [heure]" | Ouvrir Tracking |
| Camion en route | WebSocket | "Le camion est en route vers votre zone" | Ouvrir Tracking |
| Camion arrivé | WebSocket | "Le camion est arrivals à votre adresse" | Ouvrir Tracking |
| Collecte terminée | WebSocket | "Collecte terminée ! Merci." | Ouvrir Historique |
| Incident detecté | WebSocket | "Un incident détecté : [cause]. Action en cours." | Ouvrir Alertes |
| Rappel créneau | Cron (24h avant) | "Rappel : collecte demain à [heure]" | Ouvrir Dashboard |
| Facture disponible | POST /payments | "Votre reçu est disponible" | Ouvrir Profil |

### 4.2 Implémentation Technique
- **Provider** : Firebase Cloud Messaging (FCM) pour Android, Apple Push Notification Service (APNS) pour iOS
- **Payload** : Titre, corps, données (missionId, type), deep link
- **Gestion** : Permission demande en premier lancement, préférencesmodifiable dans Profil

### 4.3 Deep Links
| Path | Écran cible |
|------|-------------|
| `myapp://tracking/{missionId}` | Tracking mission |
| `myapp://history` | Historique |
| `myapp://alerts/{alertId}` | Détail alerte |
| `myapp://payment` | Paiements |

---

## 5. Sécurité

### 5.1 Authentification
| Mécanisme | Détail |
|-----------|--------|
| JWT Access Token | Durée : 15 min, stockage en mémoire (non-persistant) |
| JWT Refresh Token | Durée : 7 jours, stockage chiffré (Keychain/Keystore) |
| 2FA TOTP | Optionnel, basé sur Time-based One-Time Password (Google Authenticator compatible) |

### 5.2 Transport
- **TLS 1.3** obligatoire pour toutes les requêtes
- **Certificate Pinning** sur les endpoints API critiques
- **WebSocket WSS** pour le tracking temps réel

### 5.3 Stockage Local
| Donnée | Méthode |
|--------|---------|
| JWT Refresh Token | Chiffré via iOS Keychain / Android Keystore |
| Données utilisateur | Chiffrement AES-256 si données sensibles stockées locally |
| Préférences UI | Non sensible, stockage standard |

### 5.4 Biométrie
- **Face ID / Touch ID** : Optionnel pour déverrouiller lapp ou valider paiement
- **Android BiometricPrompt** :指纹/面部识别

### 5.5 Détection Fraude
- Limitation de requêtes (rate limiting côté API)
- Jeton deDEVICEID pour éviter spoofing
- Analyse comportementale (patterns de requêtes inhabituels)

---

## 6. Paiements

### 6.1 Providers
| Provider | Usage |
|----------|-------|
| **Stripe** | Paiement par carte, Apple Pay, Google Pay |
| **Adyen** | Alternative, support multi-pays, wallets locaux |

### 6.2 Flux de Paiement
```
1. [App] POST /api/v1/payments/intent → amount, currency, customerId
2. [API] Créer PaymentIntent → retourner clientSecret
3. [App] Stripe Elements / Adyen Drop-in → Collecte carte
4. [App] Confirmer paiement → POST /api/v1/payments/confirm
5. [API] Vérifier statut → Webhook stripe/adyen
6. [App] Afficher succès/échec → Notification reçu par email
```

### 6.3 Moyens de Paiement Supportés
- Carte bancaire (Visa, Mastercard, Amex)
- Apple Pay
- Google Pay
- Prélèvement SEPA (optionnel)
- Portefeuille in-app (crédits)

### 6.4 Abonnements
| Plan | Fonctionnalités |
|------|------------------|
| **Essai** | 1 collecte gratuite |
| **Standard** | Collectes à la demande, tarifs standards |
| **Premium** | Collectes illimitées, priorité, tarifs réduits |
| **Pro** | Gestion multi-zones, API, facturation mensuelle |

### 6.5 Sécurité Paiements
- **PCI DSS compliant** : Stripe/Adyen gèrent les données carte (pas de stockage local)
- **3D Secure** : Authentification obligatoire pour transactions Elevated
- **Tokenisation** : Chaque transaction utilise un token éphémère

---

## 7. Stack Technique Recommandée

### 7.1 Mobile
| Couche | Tech |
|--------|------|
| **Framework** | React Native (cross-platform) ou Flutter |
| **State Management** | Redux Toolkit / Riverpod |
| **Navigation** | React Navigation / GoRouter |
| **HTTP Client** | Axios + interceptors |
| **WebSocket** | socket.io-client |
| **Storage** | react-native-keychain / flutter_secure_storage |
| **Maps** | Mapbox / Google Maps SDK |
| **Push** | Firebase Cloud Messaging |
| **Payments** | Stripe SDK / Adyen SDK |

### 7.2 Backend (契约)
| Composant | Tech |
|-----------|------|
| **API** | Node.js (Express/Fastify) ou Go |
| **Auth** | JWT + refresh token rotation |
| **WebSocket** | Socket.io / native ws |
| **DB** | PostgreSQL (données) + Redis (cache/temps réel) |
| **Push** | Firebase Admin SDK |
| **Payments** | Stripe API / Adyen API |

---

## 8. Résumé User Stories

| ID | User Story | Écran(s) |
|----|------------|----------|
| US01 | En tant quutilisateur, je veux mest Authenticator pour accéder à mon compte | Login, Register, 2FA |
| US02 | En tant quutilisateur, je veux visualiser ma zone sur une carte pour demander une collecte | Dashboard, Demande |
| US03 | En tant quutilisateur, je veux demander une collecte en spécifiant zone, type, date | Demande collecte |
| US04 | En tant quutilisateur, je veux suivre le camion et les drones en temps réel | Tracking |
| US05 | En tant quutilisateur, je veux recevoir des notifications push à chaque étape | Notifications |
| US06 | En tant quutilisateur, je veux voir lhistorique de mes collectes et exporter des rapports | Historique |
| US07 | En tant quutilisateur, je veux signaler un problème pendant une collecte | Alertes |
| US08 | En tant quutilisateur, je veux gérer mes moyens de paiement et voir mes factures | Profil, Paiements |
| US09 | En tant quutilisateur, je veux activer la biométrie pour sécuriser laccès | Profil, Sécurité |