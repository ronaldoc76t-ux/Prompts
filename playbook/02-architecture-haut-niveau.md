# Architecture Haut-Niveau — Système Camion-Benne Autonome + Drones Collecteurs

**Version :** 1.0  
**Date :** 2026-03-31  
**Projet :** Système de collecte déchets autonome multi-agents  
**Contexte :** Camion en mouvement continu + flotte drones + cloud + mobile

---

## 1. Diagramme Logique Haut-Niveau

```mermaid
graph TB
    subgraph "🌍 Environnement Extérieur"
        GPS["🌐 Réseau GPS / GNSS"]
        MAP["🗺️ Données cartographiques urbaines"]
        METEO["🌤️ Météo / Conditions environnementales"]
    end

    subgraph "🚛 Système Camion Autonome"
        TRUCK_SENS["Capteurs camion<br/>(LiDAR, Caméra, Radar, GPS, IMU)"]
        TRUCK_NAV["Node Navigation<br/>(Nav2)"]
        TRUCK_PRED["Module Prédiction<br/>Trajectoire"]
        TRUCK_CTRL["Contrôleur<br/>Véhicule"]
        TRUCK_HOPPER["Gestion trémie<br/>(Réception drones)"]
        TRUCK_COM["Module Communication<br/>(5G/WiFi)"]
    end

    subgraph "🛸 Flotte Drones Collecteurs"
        DRONE_1["Drone #1"]
        DRONE_2["Drone #2"]
        DRONE_N["Drone #N"]
        
        subgraph "Drone Type"
            DRONE_SENS["Capteurs<br/>(LiDAR, Caméra, GPS)"]
            DRONE_NAV["Node Navigation<br/>(Ardupilot/Mavros)"]
            DRONE_PRED["Module Prédiction<br/>Cible mobile"]
            DRONE_GRP["Préhension<br/>(Système dépôt)"]
            DRONE_COM["Module Communication"]
        end
    end

    subgraph "☁️ Orchestrateur Multi-Agents (Backend Cloud)"
        ORCH["Orchestrateur<br/>Multi-Agents"]
        PRED_ENGINE["Moteur de Prédiction<br/>(Positions futures)"]
        MISSION_PLANNER["Planificateur<br/>Missions"]
        FLEET_MGR["Gestionnaire<br/>Flotte"]
        
        subgraph "Services Cloud"
            API_GW["API Gateway"]
            DB_PERSIST["Base de données<br/>(Trajectoires, Missions)"]
            TELEMETRY["Collecteur<br/>Télémétrie"]
            AUTH["Auth & Security"]
        end
    end

    subgraph "📱 Application Mobile"
        APP_UI["Interface utilisateur"]
        APP_API["Client API"]
        APP_NOTIF["Notifications Push"]
        APP_AUTH["Authentification"]
    end

    %% Communications
    TRUCK_COM <== "5G/WiFi<br/>Trajectoire, état" ==> ORCH
    DRONE_COM <== "5G/WiFi<br/>Missions, positions" ==> ORCH
    ORCH <== "HTTPS/WSS<br/>API REST + temps réel" ==> APP_API
    
    %% Interactions physiques
    DRONE_1 -.->|Dépôt déchets| TRUCK_HOPPER
    DRONE_2 -.->|Dépôt déchets| TRUCK_HOPPER
    DRONE_N -.->|Dépôt déchets| TRUCK_HOPPER
    
    %% Contexte
    GPS -.-> TRUCK_SENS
    GPS -.-> DRONE_SENS
    MAP -.-> TRUCK_NAV
    MAP -.-> ORCH
```

---

## 2. Rôle de Chaque Composant

### 2.1 Camion-Benne Autonome

| Composant | Rôle | criticité |
|-----------|------|-----------|
| **Module Navigation (Nav2)** | Planification chemins, évitement obstacles, suivi trajectoire continue | 🔴 Critique |
| **Module Prédiction Trajectoire** | Génération prédictions position 30-120s, partage avec orchestrateur | 🔴 Critique |
| **Contrôleur Véhicule** | Commande direction, accélération, freinage via CAN bus | 🔴 Critique |
| **Gestion Trémie** | Réception sécurisée drones,signalement disponibilité,compactage | 🟠 Élevée |
| **Module Communication** | Transmission position temps réel, réception missions, heartbeat | 🔴 Critique |
| **Capteurs** | Perception environnement (LiDAR 360°, cameras, radar, GPS RTK, IMU) | 🔴 Critique |

### 2.2 Drones Collecteurs

| Composant | Rôle | criticité |
|-----------|------|-----------|
| **Module Navigation (Ardupilot/Mavros)** | Vol autonome, waypoints, retour domicile | 🔴 Critique |
| **Module Prédiction Cible** | Estimation position future camion pour synchronisation | 🔴 Critique |
| **Système Préhension/Dépôt** | Collecte sacs, dépôt sécurisé dans trémie mobile | 🟠 Élevée |
| **Module Communication** | Heartbeat, transmission position, réception missions | 🔴 Critique |
| **Gestion Batterie** | Monitoring charge, retour基地 si batteriebasse | 🟠 Élevée |
| **Détection Sacs** | Localisation visuelle des déchets, validation collecte | 🟡 Moyenne |

### 2.3 Orchestrateur Multi-Agents (Backend)

| Composant | Rôle | criticité |
|-----------|------|-----------|
| **Moteur de Priction** | Fusion données trajectoires, prédiction position camion/drones | 🔴 Critique |
| **Planificateur Missions** | Assignation drones aux zones collecte, optimisation globale | 🔴 Critique |
| **Gestionnaire Flotte** | Monitorage état drones, redéploiement, récupération | 🟠 Élevée |
| **API Gateway** | Point entrée REST/WSS pour mobiles et agents | 🔴 Critique |
| **Base de Données** | Persistance missions, trajectoires, analytics | 🟡 Moyenne |
| **Collecteur Télémétrie** | Agrégation logs, métriques performance | 🟡 Moyenne |
| **Module Auth** | Authentification, autorisations, audit | 🟠 Élevée |

### 2.4 Application Mobile

| Composant | Rôle | criticité |
|-----------|------|-----------|
| **Client API** | Consumption des APIs REST, WebSocket temps réel | 🟠 Élevée |
| **Interface Utilisateur** | Screens collecte, suivi camion, historique | 🟡 Moyenne |
| **Notifications Push** | Alertes collecte imminente, confirmation | 🟡 Moyenne |
| **Authentification** | Login, tokens JWT, OAuth | 🟠 Élevée |

---

## 3. Flux de Données

### 3.1 Flux Principal — Collecte Déchets

```mermaid
sequenceDiagram
    participant User as "Particulier"
    participant Mobile as "App Mobile"
    participant Cloud as "Orchestrateur"
    participant Drone as "Drone Collecteur"
    participant Truck as "Camion Autonome"

    User->>Mobile: Dépose déchet (sac/bac)
    Mobile->>Cloud: Signal position déchet
    Cloud->>Cloud: Agrège demandes
    
    par Traitement parallèle
        Cloud->>Truck: Envoye trajectoire actuelle
        Cloud->>Drone: Assigne mission collecte
    end
    
    Drone->>Drone: Navigation vers point collecte
    Drone->>Drone: Détection + préhension sac
    Drone->>Cloud: Sac collecté (confirm)
    
    loop Prédiction & Synchronisation
        loop Every 100ms
            Truck->>Cloud: Position + vitesse +capteur
        end
        Cloud->>Cloud: Calcul prédiction position Truck (t+30s..t+120s)
        Cloud->>Drone: Fenêtre rendez-vous prédite
    end
    
    Drone->>Drone: Vol vers zone rendez-vous
    Drone->>Truck: Approche + synchronisation vitesse
    Drone->>Truck: Dépôt dans trémie (état: en mouvement)
    Truck->>Cloud: Confirmation dépôt
    Cloud->>Mobile: Notification collecte terminée
```

### 3.2 Flux de Communication — Topics ROS2

```mermaid
graph LR
    subgraph "Topics Camion"
        T_POS["/truck/position"]
        T_PRED["/truck/predicted_trajectory"]
        T_HOPPER["/truck/hopper_status"]
        T_CMD["/truck/cmd_vel"]
    end

    subgraph "Topics Drones"
        D_POS["/drone{ID}/position"]
        D_STATE["/drone{ID}/state"]
        D_MISSION["/drone{ID}/mission"]
        D_CMD["/drone{ID}/cmd"]
    end

    subgraph "Topics Cloud"
        C_MISSION["/cloud/missions"]
        C_ASSIGN["/cloud/assignments"]
        C_TELEMETRY["/cloud/telemetry"]
    end

    T_POS --> C_TELEMETRY
    D_POS --> C_TELEMETRY
    C_MISSION --> D_MISSION
    C_ASSIGN --> D_MISSION
    T_PRED --> D_MISSION
```

### 3.3 Flux de Données — Détails

| Flux | Source → Cible | Protocole | Fréquence | Taille msg |
|------|----------------|----------|-----------|------------|
| Position camion | Camion → Cloud | DDS/RTPS | 10 Hz | ~200 B |
| Trajectoire prédite | Camion → Cloud | HTTPS | 1 Hz | ~5 KB |
| État trémie | Camion → Cloud | HTTPS/WSS | 1 Hz | ~100 B |
| Position drone | Drone → Cloud | DDS/RTPS | 10 Hz | ~200 B |
| Mission drone | Cloud → Drone | HTTPS | Event | ~1 KB |
| Fenêtre rendez-vous | Cloud → Drone | WSS | 1 Hz | ~500 B |
| Demande collecte | Mobile → Cloud | HTTPS | Event | ~300 B |
| Confirmation | Cloud → Mobile | WSS | Event | ~200 B |

---

## 4. Contraintes Critiques

### 4.1 Contraintes Techniques

| Contrainte | Détail | Impact |
|------------|--------|--------|
| **Mouvement continu** | Le camion ne peut jamais s'arrêter pour les opérations de dépôt | Conception spéciale trémie, synchronisation dynamique |
| **Synchronisation spatio-temporelle** | Drones doivent rejoindre véhicule en mouvement | Algorithmes prédiction, contrôle coordonné |
| **Latence communication** | < 200ms bout-en-bout pour contrôle critique | Edge computing, local processing |
| **Précision positionnement** | < 10 cm relatif pour dépôt | GPS RTK + fusion capteurs |
| **Prédiction trajectoire** | 30-120 secondes d'horizon | Modèles prédictifs robustes |
| **Environnement urbain** | GPS dégradé, obstacles, interference | Redondance capteurs, localisation alternative |

### 4.2 Contraintes Opérationnelles

| Contrainte | Détail | Impact |
|------------|--------|--------|
| **Autonomie drones** | 15-25 min de vol effectif | Gestion batterie, rotation flotte |
| **Capacité trémie** | Limite volume avant vidange | Planification vidanges/transferts |
| **Conditions météo** | Vent > 40 km/h = operation suspendue | Moteur de règles, fallback |
| **Périodes urbaines** | Heures de pointe = routes différentes | Cartographie dynamique |

### 4.3 Contraintes de Sécurité

| Contrainte | Détail | Impact |
|------------|--------|--------|
| **Séparation aérienne** | Drones != espace aérien contrôlé | Géofencing,coordination ATC |
| **Chute drone** | Risque dommages tiers | Parachute, zone d'exclusion |
| **Collision véhicule** | Sécurité passengers + piétons | Détection, arrêt urgence |
| **Données personnelles** | Trajectoires = données utilisateurs | Chiffrement, anonymisation |

---

## 5. Liste des Modules Logiciels Principaux

### 5.1 Modules Camion

| Module | Responsabilité | Technologies |
|--------|---------------|--------------|
| `truck_navigation` | Navigation autonome, Nav2 | ROS2, Nav2, SLAM |
| `truck_trajectory_predictor` | Prédiction position future | Python, Kalman/ML |
| `truck_controller` | Contrôle bas-niveau véhicule | C++, CAN bus, Eigen |
| `truck_hopper_manager` | Gestion trémie, signals disponibilités | ROS2, State Machine |
| `truck_perception` | Fusion capteurs (LiDAR, cam, radar) | ROS2, OpenCV, PCL |
| `truck_communication` | Émission/reception données cloud | ROS2, DDS, HTTPS |
| `truck_safety_monitor` | Détection risques, arrêt urgence | C++, Watchdog |

### 5.2 Modules Drones

| Module | Responsabilité | Technologies |
|--------|---------------|--------------|
| `drone_navigation` | Contrôle vol, waypoints | Ardupilot, MAVROS, ROS2 |
| `drone_target_predictor` | Prédiction position camion | Python, Filter lib |
| `drone_grasping` | Contrôle bras préhension | ROS2, MoveIt |
| `drone_perception` | Détection sacs, évitement obstacles | ROS2, YOLO, PCL |
| `drone_communication` | Lien cloud, heartbeat | ROS2, MAVLink, DDS |
| `drone_battery_manager` | Monitoring, retour base | ROS2, State Machine |
| `drone_sync_controller` | Synchronisation vitesse camion | ROS2, Controllers |

### 5.3 Modules Backend/Cloud

| Module | Responsabilité | Technologies |
|--------|---------------|--------------|
| `mission_orchestrator` | Assignation missions drones | Python/Go, gRPC |
| `trajectory_fusion_engine` | Fusion prédictions, calcul fenêtres | Python, NumPy, ML |
| `fleet_manager` | Gestion état flotte, redéploiement | Go, Redis, PostgreSQL |
| `telemetry_collector` | Agrégation logs/métriques | Go, InfluxDB, Telegraf |
| `api_gateway` | APIs REST + WSS | Go/Kong, JWT, TLS |
| `user_manager` | Auth, profiles, permissions | Go, PostgreSQL, OAuth |
| `notification_service` | Push notifications | Go, FCM/APNs |

### 5.4 Modules Mobile

| Module | Responsabilité | Technologies |
|--------|---------------|--------------|
| `mobile_api_client` | Consommation API | Flutter/React Native, Dio |
| `map_view` | Affichage carte temps réel | Mapbox/Google Maps |
| `collection_flow` | Workflow demande collecte | Flutter, BLoC |
| `notification_handler` | Réception push, actions | Flutter, Firebase |
| `auth_provider` | Gestion tokens, login | Flutter, SecureStorage |

---

## 6. Risques Majeurs + Stratégies d'Atténuation

### 6.1 Risques Techniques

| ID | Risque | Probabilité | Impact | Stratégie d'Atténuation |
|----|--------|--------------|--------|------------------------|
| R1 | **Échec synchronisation drone-camion** | Élevée | Critique | Redondance prédiction, fenêtre宽容, mode dégradé retour |
| R2 | **Perte signal GPS en zone urbaine** | Moyenne | Élevé | Fusion IMU + LiDAR SLAM, positionnement visuel |
| R3 | **Latence réseau > 200ms** | Moyenne | Élevé | Traitement local, buffer prédiction, mode dégradé autonome |
| R4 | **Collision drone avec camion** | Faible | Critique | Géofencing dynamique, contrôle séparation, parachute |
| R5 | **Batterie drone vidée en vol** | Moyenne | Élevé | Seuil retour configurable, drone rescue standby |
| R6 | **Panne système navigation camion** | Faible | Critique | Mode dégradé (stop sécurisé), backup sensors |

### 6.2 Risques Opérationnels

| ID | Risque | Probabilité | Impact | Stratégie d'Atténuation |
|----|--------|--------------|--------|------------------------|
| R7 | **Conditions météo défavorables** | Moyenne | Élevé | Moteur de règles, suspension automatique, planning alternatif |
| R8 | **Zone de collecte inaccessible** | Moyenne | Moyen | Zones backup, notification utilisateur, réassignation |
| R9 | **Saturation trémie** | Faible | Moyen | Monitoring niveau, vidange programmée, alertes |
| R10 | **Multi-drones concurrence même zone** | Moyenne | Moyen | Algorithme distribuée, priorité, séquencement |

### 6.3 Risques Sécurité/Données

| ID | Risque | Probabilité | Impact | Stratégie d'Atténuation |
|----|--------|--------------|--------|------------------------|
| R11 | **Interception communications** | Faible | Élevé | Chiffrement E2E, TLS 1.3, certificats mutualisés |
| R12 | **Usurpation identité drone/camion** | Faible | Critique | Authentification mutuelle, signature messages |
| R13 | **Données utilisateur fuites** | Faible | Élevé | Anonymisation, RGPD compliance, encryption at rest |
| R14 | **Déni de service (DDoS)** | Moyenne | Moyen | Rate limiting, WAF, autoscaling |

### 6.4 Matrice de Priorisation

```mermaid
quadrantChart
    title Matrice Risques (Impact vs Probabilité)
    x-axis Faible probabilité --> Élevée probabilité
    y-axis Faible impact --> Impact critique
    quadrant-1 "Critiques (Action immédiate)"
    quadrant-2 "Surveiller (Mitigation)"
    quadrant-3 "Accepter (Monitoring)"
    quadrant-4 "Traiter (Planification)"
    R1: [0.7, 0.9]
    R4: [0.2, 0.95]
    R6: [0.1, 0.95]
    R2: [0.5, 0.7]
    R3: [0.4, 0.6]
    R5: [0.4, 0.65]
    R7: [0.5, 0.5]
    R8: [0.4, 0.4]
    R9: [0.2, 0.5]
    R10: [0.5, 0.45]
    R11: [0.2, 0.6]
    R12: [0.1, 0.8]
    R13: [0.2, 0.7]
    R14: [0.4, 0.4]
```

---

## Annexe : Interfaces de Communication

### API REST — Endpoints Principaux

| Méthode | Endpoint | Description |
|---------|----------|-------------|
| POST | `/api/v1/collections` | Créer demande collecte |
| GET | `/api/v1/collections/{id}` | Statut collecte |
| GET | `/api/v1/truck/status` | Statut temps réel camion |
| GET | `/api/v1/drones` | Liste drones disponibles |
| GET | `/api/v1/trajectories/truck` | Trajectoire + prédiction |
| WS | `/ws/telemetry` | Flux temps réel |

### Topics ROS2 —Résumé

| Topic | Type | Fréquence | Sujets |
|-------|------|-----------|--------|
| `/truck/gnss` | sensor_msgs/NavSatFix | 10 Hz | Position GPS |
| `/truck/imu` | sensor_msgs/Imu | 100 Hz | IMU |
| `/truck/predicted_path` | nav_msgs/Path | 1 Hz | Trajectoire future |
| `/drone/{id}/local_pose` | geometry_msgs/Pose | 10 Hz | Position locale drone |
| `/drone/{id}/mission` | custom_msgs/Mission | Event | Mission assignée |

---

*Document généré dans le cadre du projet Camion-Benne Autonome + Drones Collecteurs*
*Prochaine étape : Architecture détaillée par composant*