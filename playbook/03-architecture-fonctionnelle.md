# Architecture Fonctionnelle Complète

## Système Multi-Agents : Camion-Benne Autonome + Drones Collecteurs

### Vue d'Ensemble

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                        PLATEFORME CENTRALISÉE                                │
│  ┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐       │
│  │   BACKEND CLOUD │◄──►│  ORCHESTRATEUR  │◄──►│   BASE DE DONNÉES│       │
│  │   (API REST)    │    │  (Mission Mgmt) │    │   (MongoDB)     │       │
│  └────────┬────────┘    └────────┬────────┘    └─────────────────┘       │
│           │                      │                                         │
│           │         ┌────────────┴────────────┐                            │
│           │         │   MESSAGE BROKER       │                            │
│           │         │   (Redis/RabbitMQ)    │                            │
│           └─────────┼────────────┬───────────┘                            │
│                     │            │                                        │
└─────────────────────┼────────────┼────────────────────────────────────────┘
                      │            │
         ┌────────────┴───┐    ┌───┴────────────┐
         │  APP MOBILE    │    │  CAMION-BENNE  │
         │  (Supervision) │    │  (En mouvement)│
         └────────────────┘    └───────┬────────┘
                                        │
                              ┌─────────┴─────────┐
                              │   FLOTTE DRONES   │
                              │   (N drones)      │
                              └───────────────────┘
```

---

## 1. Cas d'Usage Détaillés

### 1.1 UC-001 : Lancement de Mission

**Description** : L'opérateur initie une mission de collecte depuis le backend ou l'application mobile.

**Acteurs** : Opérateur, Backend, Orchestrateur

**User Story** :
```
En tant qu'opérateur,
Je veux lancer une mission de collecte de déchets,
Afin que le système orchestré commence les opérations de ramassage.
```

**Critères d'Acceptance (GWT)** :

| Condition | Description |
|-----------|-------------|
| **GIVEN** | Le système est opérationnel, GPS valide, tous les composants connectés |
| **WHEN** | L'opérateur appuie sur "Démarrer Mission" avec zone définie |
| **THEN** | Mission créée avec ID unique, status = "PLANIFIEE" |
| **AND** | Orchestrateur notifié, drones assignés, camion notifié du trajet |
| **AND** | Confirmation affichée sur mobile dans les 3 secondes |

**Flux** :
```
Opérateur → [Démarrer Mission] → Backend → Orchestrateur
Orchestrateur → [Assigner Drones] → Flotte
Orchestrateur → [Calculer Trajet] → Camion
Backend → [Retour Confirmation] → App Mobile
```

---

### 1.2 UC-002 : Ramassage Déchets

**Description** : Un drone détecte, approche et collecte un déchet.

**Acteurs** : Drone, Capteurs, Orchestrateur, Backend

**User Story** :
```
En tant que drone,
Je veux détecter et collecter un déchet identifié,
Afin de le transporter vers le point de rendez-vous avec le camion.
```

**Critères d'Acceptance** :

| Condition | Description |
|-----------|-------------|
| **GIVEN** | Drone en vol,mission active, zone de collecte définie |
| **WHEN** | Capteur détecte déchet (vision/thermique), confiance > 85% |
| **THEN** | Déchet tracké, drone approche, bras collecteur activé |
| **AND** | Déchet confirmé collecté, status = "COLLECTE" |
| **AND** | Position enregistrée, NOTIF à l'orchestrateur |

**Machine à états Drone** :
```
┌─────────┐   detection    ┌─────────┐   approche    ┌─────────┐
│  EN_VOL │ ─────────────► │ DETECTE │ ────────────► │COLLECTE │
└─────────┘                └─────────┘                └────┬────┘
      │                                               │
      │ échoue                                       │ déposé
      │                                    ┌─────────┴─────────┐
      └───────────────────────────────────►│   EN_ROUTE_RV   │
                                            └──────────────────┘
```

---

### 1.3 UC-003 : Rendez-Vous Dynamique (Critical)

**Description** : Le drone exécute un rendez-vous dynamique avec le camion en mouvement.

**Acteurs** : Drone, Camion, Orchestrateur

**Contrainte** : Le camion NE S'ARRÊTE JAMAIS. Le drone doit calculer une interception.

**User Story** :
```
En tant que drone,
Je veux effectuer un rendu de déchet au camion sans qu'il s'arrête,
Afin de maintenir la continuité opérationnelle du système.
```

**Critères d'Acceptance** :

| Condition | Description |
|-----------|-------------|
| **GIVEN** | Drone a un déchet, camion en mouvement, connexion établie |
| **WHEN** | Distance < 50m et vitesse relative compatible |
| **THEN** | Calcul interception en temps réel (prediction trajectoire) |
| **AND** | Drone同步 à la vitesse du camion |
| **AND** | Dépôt sécurisé, confirmation timestampée |
| **AND** | Camion accuse réception sans arrêter |

**Algorithme de Rendez-Vous** :
```
┌────────────────────────────────────────────────────────────────┐
│                   CALCUL INTERCEPTION                          │
│                                                                │
│  Entrées:                                                     │
│    - PositionCamion(t), VecteurVitesseCamion                   │
│    - PositionDrone(t), VecteurVitesseDrone                     │
│    - HauteurDrop = 5m au-dessus du camion                      │
│                                                                │
│  Process:                                                      │
│    1. Prédire PositionCamion(t+Δt) avec Kalman Filter          │
│    2. Calculer point intercept à hauteur h=5m                  │
│    3. Générer trajectoire lissée (spline cubique)              │
│    4. Vérifier accessibilité et sécurité                       │
│    5. Ajuster en temps réel si dérive > 2m                     │
│                                                                │
│  Sortie: Trajectoire validée ou fallback (report)             │
└────────────────────────────────────────────────────────────────┘
```

---

### 1.4 UC-004 : Retour et Recharge Drone

**Description** : Après dépôt, le drone retourne à sa base ou au point de recharge.

**Acteurs** : Drone, Station/Recharge, Orchestrateur

**User Story** :
```
En tant que drone,
Je veux retourner à ma station de recharge après une série de collecte,
Afin d'être prêt pour une prochaine mission.
```

**Critères d'Acceptance** :

| Condition | Description |
|-----------|-------------|
| **GIVEN** | Drone a déposé tous déchets, batterie < 40% ou mission terminée |
| **WHEN** | Orchestrateur notifie "RETOUR_BASE" |
| **THEN** | Calcul trajet optimal vers station la plus proche |
| **AND** | Vol de retour, atterrissage automatique |
| **AND** | Connexion chargeur, début recharge |
| **AND** | Status = "RECHARGING", NOTIF periodicique batterie |

---

### 1.5 UC-005 : Supervision Mobile

**Description** : L'opérateur supervise en temps réel depuis l'application mobile.

**Acteurs** : Opérateur, App Mobile, Backend

**User Story** :
```
En tant qu'opérateur,
Je veux voir l'état de tous les composants en temps réel,
Afin de superviser les opérations et intervenir si nécessaire.
```

**Critères d'Acceptance** :

| Condition | Description |
|-----------|-------------|
| **GIVEN** | App connectée, session auth validée |
| **WHEN** | Dashboard chargé |
| **THEN** | Carte affiche position camion + tous drones |
| **AND** | Indicateurs statut (vert/orange/rouge) par composant |
| **AND** | Alerts en temps réel si anomalie (< 1s latence) |

---

## 2. Flux Opérationnels

### 2.1 Flux Principal : Cycle de Collection Complet

```
┌──────────────────────────────────────────────────────────────────────────────────┐
│                          FLUX OPÉRATIONNEL PRINCIPAL                              │
└──────────────────────────────────────────────────────────────────────────────────┘

   ┌─────────┐      ┌──────────────┐      ┌─────────────┐      ┌─────────────┐
   │ BACKEND │      │ ORCHESTRATEUR │      │    DRONE    │      │   CAMION    │
   └────┬────┘      └───────┬───────┘      └──────┬──────┘      └──────┬──────┘
        │                  │                      │                   │
        │ 1. CREATE_MISSION │                      │                   │
        │─────────────────►│                      │                   │
        │                  │                      │                   │
        │                  │ 2. PLANIFY_MISSION   │                   │
        │                  │─────────────────────►│                   │
        │                  │                      │                   │
        │                  │    3. ACK + STATUS   │                   │
        │                  │◄─────────────────────│                   │
        │                  │                      │                   │
        │                  │ 4. SEND_ROUTE        │                   │
        │                  │────────────────────────────────────────►│
        │                  │                      │                   │
        │                  │                  5. MOVE_TO_ZONE       │
        │                  │◄────────────────────────────────────────│
        │                  │                      │                   │
        │                  │ 6. DRONE_TO_COLLECT  │                   │
        │                  │◄─────────────────────│                   │
        │                  │                      │                   │
        │                  │              7. DETECT + COLLECT        │
        │                  │◄─────────────────────│                   │
        │                  │                      │                   │
        │                  │ 8. REQUEST_RENDEZVOUS│                   │
        │                  │◄─────────────────────│                   │
        │                  │                      │                   │
        │                  │ 9. CALCUL_INTERCEPT  │                   │
        │                  │─────────────────────►│                   │
        │                  │                      │                   │
        │                  │              10. INTERCEPT_MOVE         │
        │                  │◄────────────────────────────────────────│
        │                  │                      │                   │
        │                  │           11. DEPOSIT_WASTE             │
        │                  │◄─────────────────────│                   │
        │                  │                      │                   │
        │                  │     12. ACK_DEPOSIT  │                   │
        │                  │────────────────────────────────────────►│
        │                  │                      │                   │
        │                  │          13. REPEAT OR RETURN           │
        │                  │◄─────────────────────│                   │
        │                  │                      │                   │
        │    14. STATUS_UPDATE                    │                   │
        │◄─────────────────│                      │                   │
        │                  │                      │                   │
```

### 2.2 Flux Décisionnel : Gestion des Rendez-Vous

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                     FLUX DÉCISIONNEL RENDEZ-VOUS                            │
└─────────────────────────────────────────────────────────────────────────────┘

    DRONE                    ORCHESTRATEUR                   CAMION
      │                          │                              │
      │  REQ_RENDEZVOUS          │                              │
      │─────────────────────────►│                              │
      │                          │                              │
      │                    ┌─────┴─────┐                       │
      │                    │ Calcul    │                       │
      │                    │ Trajectoire│                      │
      │                    │ Interception│                     │
      │                    └─────┬─────┘                       │
      │                          │                              │
      │                          │  GET_POSITION_PROJECTED     │
      │                          │─────────────────────────────►│
      │                          │                              │
      │                          │  POSITION_UPDATE            │
      │                          │◄─────────────────────────────│
      │                          │                              │
      │                   ┌──────┴──────┐                       │
      │                   │ Validate    │                       │
      │                   │ Interception│                       │
      │                   └──────┬──────┘                       │
      │                          │                              │
      │              ┌────────────┴────────────┐                │
      │              │                         │                │
      │     ┌────────┴────────┐      ┌─────────┴────────┐      │
      │     │ Valide (OK)     │      │ Échec (RETRY)    │      │
      │     └────────┬────────┘      └────────┬────────┘      │
      │              │                         │               │
      │    ┌─────────▼─────────┐    ┌──────────▼──────────┐    │
      │    │ SEND_FLIGHT_PLAN  │    │ RESCHEDULE_RENDEZVOUS│   │
      │    │   (Drone)         │    │  (Nouvelle tentative)│   │
      │    └───────────────────┘    └─────────────────────┘    │
      │              │                         │                 │
```

---

## 3. Interactions Entre Acteurs

### 3.1 Matrice des Interactions

| De \ Vers | Backend | Orchestrateur | Camion | Drone | Mobile |
|-----------|---------|---------------|--------|-------|--------|
| **Backend** | - | CRUD Mission | Config | - | Read Status |
| **Orchestrateur** | Status Update | - | Position Sync | Mission Ctrl | - |
| **Camion** | Telemetry | Position Stream | - | Intercept | - |
| **Drone** | Telemetry | Status/State | Handoff | - | - |
| **Mobile** | Commands | - | - | - | - |

### 3.2 Protocoles de Communication

#### 3.2.1 Drone ↔ Orchestrateur

```
Topic:  drone/{drone_id}/state
Payload: {
  "drone_id": "drone_001",
  "status": "EN_VOL|COLLECTE|EN_ROUTE_RV|DEPOSE|RECHARGING",
  "position": {"lat": 45.501, "lng": -73.567, "alt": 50},
  "battery_pct": 78,
  "current_mission_id": "mission_042",
  "timestamp": "2024-01-15T10:30:00Z"
}

Topic:  orchestrator/{drone_id}/command
Payload: {
  "command": "START_COLLECTION|RETURN_BASE|CANCEL",
  "params": {...},
  "priority": "NORMAL|URGENT"
}
```

#### 3.2.2 Camion ↔ Orchestrateur

```
Topic:  truck/{truck_id}/telemetry
Payload: {
  "truck_id": "truck_001",
  "position": {"lat": 45.501, "lng": -73.567},
  "speed_kmh": 45,
  "heading_deg": 270,
  "next_stop": "intersection_042",
  "projected_positions": [
    {"lat": 45.502, "lng": -73.568, "eta_seconds": 30},
    {"lat": 45.503, "lng": -73.569, "eta_seconds": 60}
  ],
  "capacity_kg": 1200,
  "battery_pct": 65
}

Topic:  orchestrator/truck/{truck_id}/update
Payload: {
  "mission_id": "mission_042",
  "drones_assigned": ["drone_001", "drone_002"],
  "rendezvous_points": [...]
}
```

---

## 4. Séquences Temporelles

### 4.1 Séquence Complète d'une Mission

```
┌────────────────────────────────────────────────────────────────────────────────────────┐
│                        SÉQUENCE TEMPORELLE - MISSION COMPLETE                            │
└────────────────────────────────────────────────────────────────────────────────────────┘

TEMPS    BACKEND           ORCHESTRATEUR         CAMION              DRONE
│        │                    │                   │                   │
T0       │ CREATE_MISSION     │                    │                   │
├────────┼──────────────────►│                    │                   │
T0+100ms │                    │ PLANIFY            │                   │
├────────┼──────────────────►│ ────────────────►  │                   │
T0+200ms │                    │                    │ TRAJECTORY_UPDATE │
├────────┼──────────────────►│                    │ ◄────────────────  │
T0+500ms │                    │                    │ MOVE               │
├────────┼──────────────────►│                    │ ═══════════════►   │
         │                    │                    │                   │
         │                    │ DRONE_ASSIGN       │                   │
├────────┼──────────────────►│ ────────────────►  │                   │
T0+1s    │                    │                    │ START_COLLECTION  │
├────────┼──────────────────►│                    │ ◄────────────────  │
         │                    │                    │                   │
T0+5s    │                    │                    │ FLY_TO_ZONE       │
├────────┼──────────────────►│                    │ ◄────────────────  │
         │                    │                    │ DETECT_OBJECT     │
T0+10s   │                    │ ◄─────────────────│ ═══════════════►   │
├────────┼──────────────────►│                    │                   │
         │                    │                    │ APPROACH           │
T0+15s   │                    │ ◄─────────────────│ ═══════════════►   │
├────────┼──────────────────►│                    │                   │
         │                    │                    │ COLLECT            │
T0+18s   │                    │ ◄─────────────────│ ═══════════════►   │
├────────┼──────────────────►│                    │                   │
         │                    │                    │                   │
         │                    │ REQ_RENDEZVOUS      │                   │
T0+20s   │                    │ ◄─────────────────│                    │
├────────┼──────────────────►│                    │                   │
         │                    │ CALC_INTERCEPT      │                   │
         │                    │ ────────────────►  │                   │
T0+21s   │                    │                    │ INTERCEPT_PLAN    │
├────────┼──────────────────►│                    │ ◄────────────────  │
         │                    │                    │                   │
         │                    │                 GET_POS (every 100ms)│
T0+22s   │                    │ ◄─────────────────│ ◄────────────────  │
├────────┼──────────────────►│                    │                   │
         │                    │                    │ FLY_INTERCEPT     │
T0+25s   │                    │                    │ ◄────────────────  │
├────────┼──────────────────►│                    │                   │
         │                    │                    │ SYNC_SPEED        │
T0+28s   │                    │                    │ ◄────────────────  │
├────────┼──────────────────►│                    │                   │
         │                    │                    │                   │
         │                    │                    │ ALIGN_ABOVE        │
T0+30s   │                    │ ◄─────────────────│ ═══════════════►   │
├────────┼──────────────────►│                    │                   │
         │                    │                    │                   │
         │                    │                    │ DROP               │
T0+32s   │                    │ ◄─────────────────│ ═══════════════►   │
├────────┼──────────────────►│                    │                   │
         │                    │                    │                   │
         │                    │              TRUCK_RECEIVE            │
T0+33s   │                    │ ◄─────────────────│ ═══════════════►   │
├────────┼──────────────────►│                    │                   │
         │                    │                    │                   │
         │                    │ ACK_DEPOSIT        │                   │
T0+34s   │                    │ ────────────────►  │                    │
├────────┼──────────────────►│                    │                   │
         │                    │                    │ CONFIRM_DEPOSIT   │
T0+35s   │                    │ ◄─────────────────│ ◄────────────────  │
├────────┼──────────────────►│                    │                   │
         │                    │                    │                   │
         │                    │ CHECK_MISSION      │                   │
T0+36s   │                    │ ────────────────►  │                   │
├────────┼──────────────────►│                    │                   │
         │                    │                    │                   │
         │                    │ [Plus d'objets?]   │                   │
         │                    │    └── OUI         │                   │
         │                    │                    │                   │
         │                    │ NEXT_COLLECTION    │                   │
T0+37s   │                    │ ────────────────►  │                   │
├────────┼──────────────────►│                    │                   │
         │                    │                    │ NEXT_OBJECT       │
T0+38s   │                    │ ◄─────────────────│ ◄────────────────  │
├────────┼──────────────────►│                    │                   │
```

### 4.2 Points de Synchronisation Critiques

```
┌────────────────────────────────────────────────────────────────────────────────┐
│                    POINTS DE SYNCHRONISATION CRITIQUES                         │
└────────────────────────────────────────────────────────────────────────────────┘

┌────────────┬──────────────────────────────────────────────────────────────────┐
│  POINT     │  DESCRIPTION                                                      │
├────────────┼──────────────────────────────────────────────────────────────────┤
│  PS-1      │  Mission Start: Backend → Orchestrateur (100ms max)               │
│  PS-2      │  Route Update: Orchestrateur → Camion (500ms max)                 │
│  PS-3      │  Drone Assign: Orchestrateur → Drone (200ms max)                 │
│  PS-4      │  Intercept Calculation: Temps réel (< 50ms par itération)        │
│  PS-5      │  Position Sync: Camion → Orchestrateur (100ms, heartbeat)        │
│  PS-6      │  Deposit Confirm: Camion → Orchestrateur → Backend (< 200ms)     │
│  PS-7      │  Status Update: Backend → Mobile (< 1s)                           │
└────────────┴──────────────────────────────────────────────────────────────────┘
```

---

## 5. Préconditions et Postconditions

### 5.1 Matrice des Conditions

| Cas d'Usage | Préconditions | Postconditions |
|-------------|---------------|----------------|
| **UC-001** | - Backend en ligne<br>- Orchestrateur connecté<br>- Au moins 1 drone dispo<br>- Camion en service<br>- GPS valide | - Mission.status = "PLANIFIEE"<br>- Drones assignés<br>- Trajet camion calculé<br>- Notification envoyée |
| **UC-002** | - Drone.status = "EN_VOL"<br>- Zone de collecte définie<br>- Capteurs opérationnels<br>- Batterie > 30% | - Déchet collecté<br>- Déchet.position enregistrée<br>- Drone.status = "EN_ROUTE_RV" |
| **UC-003** | - Drone a déchet<br>- Camion en mouvement<br>- Connexion établie<br>- Distance < 500m | - Déchet déposé dans benne<br>- Camion.acknowledged<br>- Drone.status mis à jour |
| **UC-004** | - Drone.status = "COLLECTE" ou "EN_VOL"<br>- Batterie < 40% OU mission terminée<br>- Station reachable | - Drone.atterri<br>- Drone.status = "RECHARGING"<br>- Chargement actif |
| **UC-005** | - Session utilisateur valide<br>- App ouverte<br>- Connexion internet | - Dashboard affiché<br>- Positions en temps réel<br>- Alerts actives |

### 5.2 Conditions de Succès Globales

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                      CONDITIONS DE SUCCÈS SYSTÈME                          │
└─────────────────────────────────────────────────────────────────────────────┘

CRITÉRE                    DÉFINITION                         SEUIL MIN
─────────────────────────────────────────────────────────────────────────────
Disponibilité système     % temps où système opérationnel      > 99.5%
Temps de réponse RV        Latence calcul interception         < 100ms
Précision interception    Écart position réelle vs prédite    < 1.5m
Taux collecte              Déchets collectés / proposés       > 90%
Batterie min               Seuil critique avant retour forcé   > 15%
Latence mobile             Status → interface utilisateur      < 2s
```

---

## 6. Schéma d'État Global

### 6.1 Machine à États du Système

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                     MACHINE À ÉTATS SYSTÈME                                 │
└─────────────────────────────────────────────────────────────────────────────┘

                           ┌─────────────────┐
                           │    INITIAL      │
                           │   (Booting)     │
                           └────────┬────────┘
                                    │
                           ┌────────▼────────┐
                           │   OPERATIONAL   │
                           │  (Tous services │
                           │    alive)       │
                           └────────┬────────┘
                                    │
              ┌─────────────────────┼─────────────────────┐
              │                     │                     │
     ┌────────▼────────┐   ┌────────▼────────┐   ┌────────▼────────┐
     │  MISSION_ACTIVE │   │  DEGRADED_MODE  │   │  MAINTENANCE    │
     │  (Collecte en    │   │  (1+ composants │   │  (Update/      │
     │   cours)        │   │   indispos)     │   │   Réparation)  │
     └────────┬────────┘   └────────┬────────┘   └────────┬────────┘
              │                     │                     │
              │            ┌────────▼────────┐            │
              │            │  RECOVERY      │            │
              │            │  Auto ou manuel│            │
              │            └────────┬────────┘            │
              │                     │                     │
              └─────────────────────┴─────────────────────┘
                                    │
                           ┌────────▼────────┐
                           │    SHUTDOWN    │
                           │  (Arrêt contrôlé)│
                           └─────────────────┘
```

### 6.2 Diagramme de Déploiement

```
┌─────────────────────────────────────────────────────────────────────────────────┐
│                        DÉPLOIEMENT COMPOSANTS                                  │
└─────────────────────────────────────────────────────────────────────────────────┘

┌─────────────────────┐                ┌─────────────────────┐
│   CLIENT MOBILE     │                │      AWS/GCP        │
│                     │                │                     │
│  ┌───────────────┐  │   HTTPS/WSS    │  ┌───────────────┐  │
│  │  React Native │  │◄──────────────►│  │   API Gateway │  │
│  │  / Flutter    │  │                │  └───────┬───────┘  │
│  └───────────────┘  │                │          │          │
└─────────────────────┘                │  ┌───────┴───────┐  │
                                      │  │  Orchestrator │  │
                                      │  │   Service     │  │
                                      │  └───────┬───────┘  │
                                      │          │          │
                                      │  ┌───────┴───────┐  │
                                      │  │  Redis/Rabbit │  │
                                      │  │     MQ        │  │
                                      │  └───────┬───────┘  │
                                      │          │          │
                                      │  ┌───────┴───────┐  │
                                      │  │  PostgreSQL   │  │
                                      │  │  + TimescaleDB│  │
                                      │  └───────────────┘  │
                                      └──────────┬──────────┘
                                                 │
                    ┌────────────────────────────┼────────────────────────────┐
                    │                            │                            │
        ┌───────────▼───────────┐    ┌───────────▼───────────┐    ┌────────▼────────┐
        │       CAMION          │    │        DRONE(S)       │    │    STATION      │
        │   (Edge Computing)    │    │    (Edge Computing)   │    │   RECHARGE      │
        │                      │    │                       │    │                 │
        │  ┌────────────────┐  │    │  ┌────────────────┐   │    │  ┌───────────┐  │
        │  │  ROS2 Node    │  │    │  │  ROS2 Node    │   │    │  │  IoT Hub  │  │
        │  │  - Navigation │  │    │  │  - Flight Ctrl │   │    │  └───────────┘  │
        │  │  - Telemetry  │  │    │  │  - Perception │   │    │                 │
        │  │  - Position   │  │    │  │  - Collection │   │    └─────────────────┘
        │  └────────────────┘  │    │  └────────────────┘   │                      │
        │                     │    │                       │                      │
        │  MQTT Bridge        │    │  MQTT Bridge          │                      │
        │  to Cloud           │    │  to Cloud             │                      │
        └─────────────────────┘    └───────────────────────┘                      │
```

---

## 7. Gestion des Risques et Fallbacks

### 7.1 Scénarios de Dégradation

| Scénario | Déclencheur | Action |
|----------|-------------|--------|
| **Échec RV** | Calcul interception échoue 3x | Drone retourne à station, report mission |
| **Perte com** | Timeout > 5s | Drone hover, mode dégradé, tentative reconnexion |
| **Batterie critique** | < 15% | Atterrissage immédiat sécurisé |
| **Camion arrêté** | Speed = 0 > 10s | Annulation RV, reprogrammation |
| **Drone indisponible** | Hors service | Réassignation automatique autre drone |

---

## 8. Résumé des Livrables

| Élément | Section | Status |
|---------|---------|--------|
| ✅ 5 Cas d'usage détaillés | Section 1 | Complet |
| ✅ Flux opérationnels | Section 2 | Complet |
| ✅ Interactions acteurs | Section 3 | Complet |
| ✅ Séquences temporelles | Section 4 | Complet |
| ✅ Pré/Postconditions | Section 5 | Complet |
| ✅ Schémas architecturaux | Section 6 | Complet |
| ✅ Gestion risques | Section 7 | Complet |

---

*Document généré pour le playbook 03 - Architecture Fonctionnelle*
*Version : 1.0*
*Date : 2026-03-31*