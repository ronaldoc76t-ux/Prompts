# Diagrammes Mermaid - Projet Camion-Benne Autonome + Drones Collecteurs

## 1. Diagramme Haut-Niveau du Système

```mermaid
flowchart TB
    subgraph Véhicule
        Camion["🚛 Camion-benne autonome"]
        LiDAR["LiDAR"]
        Caméra["Caméras"]
        GPS["GPS RTK"]
    end

    subgraph Drones
        D1["Drone 1"]
        D2["Drone 2"]
        Dn["Drone N"]
    end

    subgraph Cloud
        API["API Gateway"]
        Auth["Auth Service"]
        DB[("Base de données")]
        Cache["Redis Cache"]
        Orch["Orchestrateur\nMulti-Agents"]
        AI["Service IA\n(ML/DL)"]
    end

    subgraph Client
        Mobile["📱 App Mobile"]
        Web["🌐 Dashboard Web"]
    end

    Camion -->|Capteurs| LiDAR
    Camion -->|Capteurs| Caméra
    Camion -->|Localisation| GPS
    Camion <-->|DDS/5G| D1
    Camion <-->|DDS/5G| D2
    Camion <-->|DDS/5G| Dn

    D1 -->|MQTT| API
    D2 -->|MQTT| API
    Dn -->|MQTT| API
    Camion -->|gRPC| API

    API --> Auth
    API --> Orch
    API --> AI
    API --> DB
    DB <--> Cache

    Mobile -->|REST| API
    Web -->|REST| API
```

---

## 2. Diagrammes de Flux de Données

### 2.1 Flux Principal - Collecte de Déchets

```mermaid
flowchart LR
    subgraph Entrée
        A[Point de collecte\ndétecté] --> B[Camion identifie\nla zone]
    end

    subgraph Traitement
        B --> C{Zone accessible\npar camion?}
        C -->|Oui| D[Camion se positionne]
        C -->|Non| E[Émission tâche\naux drones]
        E --> F[Drones analysent\nla zone]
        F --> G[Drones collectent\nles déchets]
        G --> H[Dépôt dans\nzone de transfert]
        H --> D
        D --> I[Camion collecte\nles déchets]
    end

    subgraph Sortie
        I --> J[Traîtement données\nde collecte]
        J --> K[Mise à jour\ncarte/DB]
    end

    style C fill:#ff9900
    style E fill:#99ccff
    style F fill:#99ccff
    style G fill:#99ccff
```

### 2.2 Flux de Communication Temps Réel

```mermaid
flowchart TB
    subgraph "Flux Temps Réel"
        subgraph Edge
            CAM[Camion] -->|DDS| BRK[Broker\nMQTT]
        end

        subgraph Air
            DRN[Drone] -->|MQTT| BRK
        end

        subgraph Cloud
            BRK --> SUB[Subscriber\nService]
            SUB --> MSG[Message\nBroker]
            MSG --> WORK[Worker\nQueue]
            WORK --> PROC[Processeur\nEvénements]
        end

        PROC --> ORCH[Orchestrateur\nMulti-Agents]
        ORCH --> DECISION[Agent de\nDécision]
        DECISION --> ACTION[Service\nAction]
    end

    style BRK fill:#ff6666
    style ORCH fill:#cc99ff
```

---

## 3. Diagrammes de Séquence Clés

### 3.1 Séquence - Détection et Collecte

```mermaid
sequenceDiagram
    participant C as Camion
    participant D as Drones
    participant B as Backend
    participant O as Orchestrateur
    participant M as App Mobile

    Note over C: Zone de collecte détectée
    C->>B: Position + Type déchets (gRPC)
    B->>O: Requête分析
    O->>O: Décision: collecteur?<br/>drone nécessaire?

    alt Camion seul
        O->>C: Confirmer collecte
        C->>C: Opération collecte
        C->>B: Fin opération (état)
    end

    alt Drone nécessaire
        O->>D: Tâche de mission
        D->>D: Vol vers zone
        D->>D: Analyse visuel
        D->>D: Collecte déchets
        D->>C: Dépôt transfert
        C->>C: Reprendre collecte
    end

    B->>M: Notification utilisateur
    M->>B: Acknowledge
```

### 3.2 Séquence - Planification de Mission

```mermaid
sequenceDiagram
    participant U as Utilisateur
    participant A as App Mobile
    participant B as Backend
    participant O as Orchestrateur
    participant C as Camion
    participant D as Drones

    U->>A: Crée mission personnalisée
    A->>B: POST /missions
    B->>O: Créer planificateur
    O->>O: Calculer route optimale

    loop Pour chaque segment
        O->>C: Assigner segment
        C->>O: Confirmer
    end

    loop Si zone drone requise
        O->>D: Assigner drone
        D->>O: Confirmer
    end

    O->>B: Plan complet
    B->>A: Plan de mission
    A->>U: Afficher carte + timing

    par Exécution
        C->>B: Mise à jour position
        D->>B: Mise à jour position
    end
```

### 3.3 Séquence - Alerte et Intervention

```mermaid
sequenceDiagram
    participant C as Camion
    participant D as Drones
    participant S as Capteurs
    participant B as Backend
    participant O as Orchestrateur
    participant A as App Mobile

    S->>C: Anomalie détectée
    C->>C: Évaluation locale
    C->>B: Signal alerte (gRPC)

    B->>O: Requête intervention
    O->>O: Analyse gravité

    alt Urgent
        O->>B: Escalade alerte
        B->>A: Push notification
        A->>B: Ack/Alerte utilisateur
        O->>D: Mission drone urgence
    end

    alt Non-urgent
        O->>C: Instructions correction
        C->>C: Auto-correction
    end

    O->>B: Mise à jour état
    B->>A: Mise à jour statut
```

---

## 4. Diagrammes de Composants

### 4.1 Architecture des Composants

```mermaid
graph TB
    subgraph "Client Layer"
        Mobile["Mobile App\n(React Native)"]
        Web["Web Dashboard\n(React)"]
    end

    subgraph "API Gateway Layer"
        Gateway["API Gateway\n(Kong/Traefik)"]
        LB["Load Balancer"]
        Rate["Rate Limiter"]
    end

    subgraph "Service Layer"
        Auth["Auth Service\n(JWT/OAuth)"]
        Mission["Mission Service"]
        Fleet["Fleet Management"]
        Analytics["Analytics Service"]
        Alert["Alert Service"]
    end

    subgraph "Orchestration Layer"
        Orch["Orchestrateur\nMulti-Agents"]
        Planner["Planificateur"]
        Scheduler["Scheduler"]
        Decision["Agent Decision"]
    end

    subgraph "Data Layer"
        DB[("PostgreSQL")]
        Redis["Redis"]
        S3["Object Storage\n(S3)"]
        TS["TimeSeries DB\n(InfluxDB)"]
    end

    subgraph "IoT/Edge Layer"
        MQTT["MQTT Broker"]
        Edge["Edge Computing\nUnit"]
    end

    Mobile --> Gateway
    Web --> Gateway
    Gateway --> LB
    LB --> Rate
    Rate --> Auth
    Auth --> Mission
    Auth --> Fleet

    Mission --> Orch
    Fleet --> Orch

    Orch --> Planner
    Orch --> Scheduler
    Orch --> Decision

    Mission --> DB
    Fleet --> Redis
    Analytics --> TS
    Alert --> S3

    Edge --> MQTT
    MQTT --> Gateway
```

### 4.2 Composants du Camion

```mermaid
graph TB
    subgraph "Camion - Unité de Contrôle"
        ECU["ECU Principal"]
        OS["Système\nd'exploitation\nautonome"]
    end

    subgraph "Perception"
        LiDAR["LiDAR 3D"]
        Cam["Caméra 360°"]
        Radar["Radar"]
        USS["Ultrasons"]
        GPS["GPS RTK"]
        IMU["IMU"]
    end

    subgraph "Planification"
        Nav["Navigation"]
        Path["Path Planning"]
        Obs["Obstacle\nAvoidance"]
    end

    subgraph "Contrôle"
        Throttle["Contrôle\nmoteur"]
        Brake["Freinage"]
        Steer["Direction"]
    end

    subgraph "Communication"
        DDS["DDS Pub/Sub"]
        Cellular["5G/LTE"]
        Sat["Satellite"]
    end

    LiDAR --> ECU
    Cam --> ECU
    Radar --> ECU
    USS --> ECU
    GPS --> ECU
    IMU --> ECU

    ECU --> OS
    OS --> Nav
    OS --> Path
    OS --> Obs

    Nav --> Throttle
    Path --> Steer
    Obs --> Brake

    ECU --> DDS
    ECU --> Cellular
    ECU --> Sat
```

### 4.3 Composants du Drone

```mermaid
graph TB
    subgraph "Drone - Système"
        FC["Flight Controller"]
        PX["PX4 Autopilot"]
    end

    subgraph "Sensors"
        CamDr["Caméra\nHaute Rés"]
        Thermal["Caméra\nThermique"]
        Lidar["LiDAR\nLéger"]
        GPSD["GPS"]
        Baro["Baromètre"]
    end

    subgraph "Actuators"
        Motors["Moteurs\nBrushless"]
        Gimbal["Gimbal\nStabilisé"]
        Gripper["Pince\nPréhensile"]
    end

    subgraph "Comms"
        Radio["Radio\n868MHz"]
        LTE["LTE/5G"]
        Wifi["WiFi\nMesh"]
    end

    subgraph "Power"
        Battery["Battery\nLiPo"]
        BMS["BMS"]
        PD["Power\nDistribution"]
    end

    CamDr --> FC
    Thermal --> FC
    Lidar --> FC
    GPSD --> FC
    Baro --> FC

    FC --> PX
    PX --> Motors
    PX --> Gimbal
    PX --> Gripper

    FC --> Radio
    FC --> LTE
    FC --> Wifi

    Battery --> BMS
    BMS --> PD
    PD --> FC
```

---

## 5. Diagrammes de Déploiement

### 5.1 Déploiement Multi-Zones

```mermaid
graph TD
    subgraph "Zone de Déploiement"
        subgraph "Zone Urbaine"
            Z1["Quartier 1\nCamion + 3 Drones"]
            Z2["Quartier 2\nCamion + 2 Drones"]
            Z3["Quartier 3\nCamion + 3 Drones"]
        end

        subgraph "Zone Périphérique"
            Z4["Zone Industrielle\nCamion + 4 Drones"]
            Z5["Parc\nCamion + 2 Drones"]
        end

        subgraph "Infrastructure Partagée"
            Tower[" Tours Cellulaires"]
            Edge1["Edge Node\nZone 1-2"]
            Edge2["Edge Node\nZone 3-5"]
        end

        subgraph "Cloud Régional"
            DC["Data Center\n(Région)"]
        end

        subgraph "Cloud Central"
            Cloud["Cloud\nMulti-Région"]
        end
    end

    Z1 <-->|5G| Tower
    Z2 <-->|5G| Tower
    Z3 <-->|5G| Tower
    Z4 <-->|5G| Tower
    Z5 <-->|5G| Tower

    Tower <--> Edge1
    Tower <--> Edge2

    Edge1 <--> DC
    Edge2 <--> DC

    DC <--> Cloud
```

### 5.2 Architecture Cloud Détaillée

```mermaid
graph TB
    subgraph "Cloud Provider (AWS/GCP/Azure)"
        subgraph "Region Primary"
            subgraph "VPC Main"
                ALB["Application\nLoad Balancer"]
                
                subgraph "EKS Cluster"
                    subgraph "Microservices"
                        API["API Pods"]
                        Auth["Auth Pods"]
                        Orch["Orchestrator\nPods"]
                        ML["ML Inference\nPods"]
                    end
                    
                    subgraph "Data"
                        PG["PostgreSQL\n(RDS)"]
                        RD["Redis\n(ElastiCache)"]
                        ES["Elasticsearch"]
                    end
                end

                MQ["MQTT Broker\n(EMQX/Mosquitto)"]
                Q["Message Queue\n(SQS/RabbitMQ)"]
            end

            ObjS3["Object Storage\n(S3/GCS)"]
            TS["TimeSeries DB\n(InfluxDB)"]
        end

        subgraph "Edge/Fog"
            EdgeK3s["K3s Cluster\nEdge"]
            GW["IoT Gateway"]
        end
    end

    ALB --> API
    ALB --> Auth
    API --> Orch
    API --> ML
    
    Orch --> MQ
    MQ --> GW
    
    GW <-->|MQTT| EdgeK3s
    
    API --> PG
    API --> RD
    ML --> ES
    
    API --> ObjS3
    ML --> TS
```

### 5.3 Déploiement Container (Kubernetes)

```mermaid
graph TD
    subgraph "Kubernetes Cluster"
        subgraph "Namespace: production"
            subgraph "Ingress"
                Ing["nginx-ingress"]
            end
            
            subgraph "Services"
                API_SVC["api-service"]
                AUTH_SVC["auth-service"]
                ORCH_SVC["orchestrator-service"]
            end
            
            subgraph "Deployments"
                API_DEP["api-deployment\nreplicas: 3"]
                AUTH_DEP["auth-deployment\nreplicas: 2"]
                ORCH_DEP["orchestrator-deployment\nreplicas: 5"]
            end
            
            subgraph "Config"
                CM["configmap"]
                SEC["secret"]
            end
            
            subgraph "Storage"
                PVC["persistent-volume-claim"]
            end
        end
        
        subgraph "Infrastructure"
            Node1["Node Worker 1"]
            Node2["Node Worker 2"]
            Node3["Node Worker 3"]
        end
    end

    Ing --> API_SVC
    API_SVC --> API_DEP
    AUTH_SVC --> AUTH_DEP
    ORCH_SVC --> ORCH_DEP

    API_DEP -.-> CM
    API_DEP -.-> SEC
    ORCH_DEP -.-> CM
    
    API_DEP --> PVC
    AUTH_DEP --> PVC

    API_DEP --> Node1
    API_DEP --> Node2
    AUTH_DEP --> Node1
    ORCH_DEP --> Node2
    ORCH_DEP --> Node3
```

---

## 6. Diagramme d'État - Cycle de Vie

```mermaid
stateDiagram-v2
    [*] --> Initialisation
    Initialisation --> Diagnostic: Diagnostic OK
    Diagnostic --> EnAttente: Prêt
    EnAttente --> EnMission: Mission assignée
    EnMission --> EnRoute: Déplacement
    EnRoute --> Collecte: Zone atteinte
    Collecte --> EnRoute: Fin zone
    EnRoute --> EnAttente: Mission terminée
    
    state EnMission {
        [*] --> Analyse
        Analyse --> Planification: Zone scannée
        Planification --> Exécution: Plan prêt
        Exécution --> Surveillance: En cours
        Surveillance --> Exécution: Ajustement
        Exécution --> [*]
    }
    
    EnAttente --> Alerte: Anomalie détectée
    Alerte --> Intervention: Urgence
    Intervention --> Diagnostic: Résolu
    Intervention --> EnAttente: Résolu
    
    EnAttente --> [*]: Arrêt
```

---

## 7. Récapitulatif des Flux

| Diagramme | Type | Usage |
|-----------|------|-------|
| Haut-Niveau | Flowchart | Vue d'ensemble du système |
| Flux Principal | Flowchart | Processus de collecte |
| Flux Communication | Flowchart | Temps réel IoT |
| Séquence Détection | SequenceDiagram | Scénario collecte |
| Séquence Mission | SequenceDiagram | Planification |
| Séquence Alerte | SequenceDiagram | Intervention |
| Composants API | Graph | Architecture microservices |
| Composants Camion | Graph | Hardware camion |
| Composants Drone | Graph | Hardware drone |
| Déploiement Zone | Graph | Infrastructure physique |
| Déploiement Cloud | Graph | Architecture cloud |
| Déploiement K8s | Graph | Containers |
| État | StateDiagram | Cycle de vie |

---

*Généré le 2026-03-31 - Projet Camion-Benne Autonome + Drones Collecteurs*