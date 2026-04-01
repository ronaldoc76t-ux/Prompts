# Architecture détaillée du camion-benne autonome

> **Document technique** — Camion-benne autonome à mouvement continu avec réception de drones en vol  
> **Contraintes** : Arrêt interdit · Compatibilité ROS2 · Réception drones en mouvement

---

## Table des matières

1. [Vue d'ensemble système](#1-vue-densemble-système)
2. [Partie 1 — Architecture mécanique & électronique](#2-partie-1--architecture-mécanique--électronique)
   - 1.1 [Châsis et modifications](#11-châssis-et-modifications-nécessaires)
   - 1.2 [Capteurs](#12-capteurs)
   - 1.3 [Actuateurs](#13-actuateurs)
   - 1.4 [Trémie de réception pour drones](#14-trémie-de-réception-pour-drones)
   - 1.5 [Plateforme stabilisée pour dépôt en mouvement](#15-plateforme-stabilisée-pour-dépôt-en-mouvement)
   - 1.6 [Compacteur](#16-compacteur)
   - 1.7 [Alimentation électrique](#17-alimentation-électrique)
   - 1.8 [Systèmes de sécurité](#18-systèmes-de-sécurité)
3. [Partie 2 — Architecture logicielle ROS2](#3-partie-2--architecture-logicielle-ros2)
   - 2.1 [Nodes ROS2](#21-nodes-ros2)
   - 2.2 [Topics, services et actions](#22-topics-services-et-actions)
   - 2.3 [Navigation en mouvement continu](#23-navigation-en-mouvement-continu)
   - 2.4 [Prédiction de trajectoire (30–120 s)](#24-prédiction-de-trajectoire-30--120-s)
   - 2.5 [Gestion des rendez-vous drones](#25-gestion-des-rendez-vous-drones)
   - 2.6 [Gestion de la trémie](#26-gestion-de-la-trémie)
   - 2.7 [Gestion des risques](#27-gestion-des-risques)
   - 2.8 [Interface backend](#28-interface-backend)
4. [Schéma synoptique](#4-schema-synoptique)
5. [Matrice de traçabilité exigences](#5-matrice-de-traçabilité-exigences)

---

## 1. Vue d'ensemble système

```
┌─────────────────────────────────────────────────────────────────────────────────────┐
│                        CAMION-BENNE AUTONOME (MOUVEMENT CONTINU)                   │
├─────────────────────────────────────────────────────────────────────────────────────┤
│                                                                                     │
│  ┌──────────────┐    ┌──────────────┐    ┌──────────────┐    ┌──────────────┐     │
│  │   CAPTEURS   │───▶│  PERCEPTION  │───▶│  DÉCISION    │───▶│  ACTIONNEURS │     │
│  │ LiDAR/Cam/   │    │  (ROS2)      │    │  (Planning)  │    │  (Direction/ │     │
│  │ Radar/GPS    │    │              │    │              │    │   Freinage)  │     │
│  └──────────────┘    └──────────────┘    └──────────────┘    └──────────────┘     │
│         │                    │                   │                   │             │
│         ▼                    ▼                   ▼                   ▼             │
│  ┌─────────────────────────────────────────────────────────────────────────────┐   │
│  │                        CENTRE DE CONTRÔLE ROS2                              │   │
│  │  ┌────────────┐  ┌────────────┐  ┌────────────┐  ┌────────────┐            │   │
│  │  │ Localis.   │  │ Prédiction │  │  Gestion   │  │  Interface │            │   │
│  │  │ (EKF/AMCL)│  │ Trajectoire│  │  Drones    │  │  Backend   │            │   │
│  │  └────────────┘  └────────────┘  └────────────┘  └────────────┘            │   │
│  └─────────────────────────────────────────────────────────────────────────────┘   │
│                                                                                     │
│  ┌─────────────────────────────────────────────────────────────────────────────┐   │
│  │                     TRÉMIE + PLATEFORME STABILISÉE                         │   │
│  │  [Entrée drones] ──▶ [Plateforme amortie] ──▶ [Compacteur] ──▶ [Sortie]  │   │
│  └─────────────────────────────────────────────────────────────────────────────┘   │
│                                                                                     │
└─────────────────────────────────────────────────────────────────────────────────────┘
```

### Principe de fonctionnement

| Phase | Description | Vitesse truck | État trémie |
|-------|-------------|---------------|-------------|
| Croisière | Navigation autonome sur itinéraires prédéfinis | 30-80 km/h | Fermée, compactage |
| Approche drone | Réception signal RFP from drone, calcul vecteur d'approche | 20-40 km/h | Ouverte, stabilisée |
| Dépôt | Drone libère charge, plateforme réceptionne | 10-25 km/h | Active (amortissement) |
| Repliage | Reprise vitesse cruise | 30-80 km/h | Fermée, compactage |
| Urgence | Arrêt d'urgence (jamais en marche normale) | 0 km/h | Sécurisée |

> **Contrainte clé** : Le camion NE S'ARRÊTE JAMAIS en conditions normales. L'arrêt = mode maintenance/urgence uniquement.

---

## 2. Partie 1 — Architecture mécanique & électronique

### 1.1 Châsis et modifications nécessaires

#### 2.1.1 Base véhicule

| Élément | Spécification |
|---------|----------------|
| Type | Camion benne 6x4 ou 8x4 (PTAC 26-32 tonnes) |
| Empattement | 4 200 – 5 000 mm |
| Moteur | Électrique ou hybride (pour arrêt Start-Stop impossible) |
| Transmission | Automatique Allison ou boîte роботизированная |
| Garde au sol | Réduite de 50 mm pour centre de gravité (CG) optimal |

#### 2.1.2 Modifications structurales

```
┌─────────────────────────────────────────────────────────────────┐
│                      VUE LATÉRALE CHÂSIS                         │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│   ┌─────┐                                                      │
│   │Cabine│◀── Structure reinforced + roll cage                 │
│   └─────┘                                                      │
│      │                                                           │
│   ═══╪══════════════════════════════════════════════════════    │
│   ═  ║  CHÂSIS RENFORCÉ (caisson aluminium/acier HSLA)        │
│   ═══╪══════════════════════════════════════════════════════    │
│      │        ▲            ▲            ▲                        │
│      │        │            │            │                        │
│      ▼        ▼            ▼            ▼                        │
│   ┌─────────────────────────────────────────┐                  │
│   │      PLATEFORME RÉCEPTION DRONES        │◀── +120mm         │
│   │    (amortisseurs actifs + vérins)        │    hauteur        │
│   └─────────────────────────────────────────┘                  │
│                                                                  │
│   ══════════════════════════════════════════════               │
│   ROUES (6x4 ou 8x4) + suspensions renforcées                   │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

| Modification | Objectif | Contrainte |
|--------------|----------|------------|
| Renforcement chassis arrière | Porter plateforme + trémie | +15% rigidité torsionnelle |
| Abaissement CG | Stabilité dynamique | Réduire garde au sol de 80mm |
| Passage de roue élargi | Capteurs latéraux | +200mm largeur totale |
| Arrière ouvert/berceau | Accès trémie | Structure anti-effraction IP67 |
| Bâche rigide motorisée | Étanchéité dépôt | Moteur brushless 24V |

#### 2.1.3 Points de montage capteurs

```
          AVANT                              ARRIÈRE
    ┌─────────────────┐              ┌─────────────────┐
    │                 │              │                 │
    │  [LiDAR 360°]   │              │ [LiDAR arrière] │
    │      ●          │              │       ●         │
    └────────┬────────┘              └────────┬────────┘
             │                                │
    ┌────────┴────────┐              ┌────────┴────────┐
    │                 │              │                 │
    │ [Caméra stereo] │              │ [RADAR long     │
    │      ●          │              │  portée]  ●     │
    │                 │              │                 │
    └────────┬────────┘              └────────┬────────┘
             │                                │
    ┌────────┴────────┐              ┌────────┴────────┐
    │   [GPS RTK]     │              │    [Trémie]     │
    │       ●         │              │       ███       │
    │                 │              │  [Capteurs]    │
    └─────────────────┘              └─────────────────┘
    
    ════════════════════════════════════════════════════════
    LATÉRAL (x2)              [Radar court] ●           [Caméra] ●
    ═══════════════════════════════════════════════════════
```

---

### 1.2 Capteurs

#### Tableau récapitulatif

| Catégorie | Capteur | Modèle suggéré | Qté | Champ de vue | Portée | Fonction |
|-----------|---------|----------------|-----|--------------|--------|----------|
| **LiDAR** | 360° hd | Velodyne Alpha Prime | 1 | 360°×40° | 200m | Cartographie, obstacle |
| | 360° compact | Velodyne VLP-16 | 1 | 360°×30° | 100m | Couverture zones aveugles |
| |固态 | Hesai XT32 | 2 | 120°×30° | 80m | Angles morts latéraux |
| **Caméra** | Stéréo | ZED 2i / Stereolabs | 2 | 110°×70° | 20m (stéréo) | Profondeur, classification |
| | Mono | FLIR Blackfly S | 6 | 70°×50° | 50m | Détection signalisation |
| | Thermique | FLIR Boson 640 | 2 | 95°×71° | 100m+ | Piétons, animaux, drones |
| **Radar** | Longue portée | Continental ARS 540 | 1 | ±60° | 300m | ACC, véhicule |
| | Court portée | Continental SRR 320 | 4 | ±150° | 60m |Intersection, manœuvre |
| ** localisation** | GPS RTK | u-blox ZED-F9P + antenna | 1+1 | N/A | N/A | Position cm-level |
| | IMU | XSens MTi-680G | 1 | N/A | N/A | Orientation, odométrie |
| | Odométrie | Renésco + encodeurs roues | 4 | N/A | N/A | Vitesse wheels |

#### Schéma de couverture capteurs

```
                        AVANT
                         ▲
                         │
    ┌────────────────────┼────────────────────┐
    │                    │                    │
    │    ┌──────────┐   │   ┌──────────┐     │
    │    │ LiDAR    │   │   │ LiDAR    │     │
    │    │ 360°     │   │   │ 360°     │     │
    │    └──────────┘   │   └──────────┘     │
    │                    │                    │
    │    ┌──────────┐   │   ┌──────────┐     │
    │    │ Caméra   │   │   │ RADAR    │     │
    │    │ Stéréo   │   │   │ long     │     │
    │    └──────────┘   │   │ portée   │     │
    │                    │   └──────────┘     │
    │                    │                    │
────┼────────────────────┼────────────────────┼────
    │                    │                    │
    │   [RADAR CR]   ●───┼───●   [RADAR CR]  │
    │                    │                    │
    │                ●───┼───●                │
    │              Caméra│latérale            │
    │                    │                    │
────┴────────────────────┴────────────────────┴────
                         │
                         ▼
                       ARRIÈRE
              (vue de dessus, secteurs de détection)
```

#### Spécifications ROS2

```yaml
# Capteursbridge config
sensors:
  lidar_front:
    topic: /sensors/lidar_front/points
    frame: lidar_front
    ros2_type: sensor_msgs/PointCloud2
    
  lidar_rear:
    topic: /sensors/lidar_rear/points
    frame: lidar_rear
    
  cameras:
    topics: [ /sensors/camera_left/image_raw,
              /sensors/camera_right/image_raw ]
    frame: camera_base
    
  radar:
    topic: /sensors/radar/tracks
    ros2_type: radar_msgs/RadarTrackArray
    
  gps:
    topic: /sensors/gps/fix
    ros2_type: sensor_msgs/NavSatFix
    
  imu:
    topic: /sensors/imu/data
    ros2_type: sensor_msgs/Imu
```

---

### 1.3 Actuateurs

#### 1.3.1 Système de direction

| Composant | Spécification | Interface ROS2 |
|-----------|---------------|-----------------|
| Colonne EPS | ZF Servolectric 2.0 (assist 80A) | CAN FD |
| Capteur角度 | Magnétique absolute, 0.1° précision | CAN |
| Motorisation | Brushless 24V, 1500W | Topic `/control/steering_cmd` |
| Secours | Direction hydraulique auxiliaire | Hard-wire |

#### 1.3.2 Système de freinage

| Composant | Spécification | Interface ROS2 |
|-----------|---------------|-----------------|
| Freinage，电子 | Bosch iBooster Gen2 | CAN FD |
| Étriers | AKB (air) sur disque | - |
| Assistance urgence | Brake-by-wire avec冗余 | Topic `/control/brake_cmd` |
| Frein station | Ressort + électrovanne | Action `/control/parking_brake` |

#### 1.3.3 Système de propulsion

| Mode | Moteur | Puissance | Couple | ROS2 topic |
|------|--------|-----------|--------|------------|
| Électrique | PMSM 400kW | 400 kW | 2500 Nm | `/control/throttle_cmd` |
| Hybride | Diesel + E-machine | 250 + 150 kW | 1200 + 800 Nm | `/control/engine_cmd` |

```
┌─────────────────────────────────────────────────────────────────┐
│                  ARCHITECTURE PROPULSION                         │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│   ┌─────────────────┐                                           │
│   │  VCU (Vehicle   │◀── CAN FD ──▶ [Freinage]                  │
│   │  Control Unit)  │◀── CAN FD ──▶ [Direction]                 │
│   └────────┬────────┘◀── CAN FD ──▶ [Propulsion]                │
│            │                                                     │
│   ┌────────┴────────┐                                            │
│   │   ROS2 Bridge   │◀── Ethernet ──▶ [Calculateur]              │
│   │  (Can bus/ROS2) │                                            │
│   └────────┬────────┘                                            │
│            │ Topic /control/*                                    │
│            ▼                                                     │
│   ┌─────────────────────────────────────────┐                   │
│   │            ACTIONNEURS                  │                   │
│   │  ┌─────────┐  ┌─────────┐  ┌─────────┐ │                   │
│   │  │Direction│  │Freinage │  │Propulsion│ │                   │
│   │  │ (EPS)   │  │(iBooster)│ │ (Moteur) │ │                   │
│   │  └─────────┘  └─────────┘  └─────────┘ │                   │
│   └─────────────────────────────────────────┘                   │
└─────────────────────────────────────────────────────────────────┘
```

---

### 1.4 Trémie de réception pour drones

#### 1.4.1 Spécifications fonctionnelles

| Paramètre | Valeur | Justification |
|-----------|--------|---------------|
| Ouverture utile | 2 500 × 2 000 mm | Drones lourds (DJI FlyCart 30) |
| Hauteur de réception | 3 200 mm du sol | Zone d'approche drone |
| Charge最大 | 500 kg | Capacité nominale |
| Temps d'ouverture | < 3 secondes | Synchronisation approche |
| Étanchéité | IP67 | Résistant pluie/poussière |

#### 1.4.2 Architecture mécanique trémie

```
           VUE COUPE TRANSVERSALE
    ════════════════════════════════════════
    
    ┌────────────────────────────────────────────────┐
    │              BÂCHE MOTORISÉE                   │
    │  (ouverture arrière / roll-up motorisé)        │
    └────────────────────┬───────────────────────────┘
                         │
    ═════════════════════╪══════════════════════════
                         │
              ┌──────────┴──────────┐
              │  CAPTEUR NIVEAU    │◀── Ultrason
              │     (x4)           │    LiDAR 2D
              └──────────┬──────────┘
                         │
    ┌────────────────────┼────────────────────────┐
    │                    │                        │
    │   ┌────────────────┴────────────────┐       │
    │   │      PLATEFORME RÉCEPTION       │       │
    │   │   (平板 avec pieds amortis)      │       │
    │   │   Vérins hydrauliques x4         │       │
    │   │   Amortisseurs actifs           │       │
    │   └────────────────┬────────────────┘       │
    │                    │                        │
    │   ┌────────────────┴────────────────┐       │
    │   │         COMPACTEUR              │       │
    │   │    (plaque vibrante / vis)       │       │
    │   └────────────────┬────────────────┘       │
    │                    │                        │
    └────────────────────┼────────────────────────┘
                         │
              ┌──────────┴──────────┐
              │   BENNE PRINCIPALE   │
              │   (volume 15-20 m³)   │
              └─────────────────────┘
```

#### 1.4.3 Capteurs trémie

| Capteur | Type | Fonction | ROS2 topic |
|---------|------|----------|------------|
| Niveau charge | LiDAR 2D (Tim561) | Niveau remplissage | `/truck/hopper/level` |
| Poids | Jauge contrainte (x4) | Masse charge | `/truck/hopper/weight` |
| Position plateforme | Encodeur + IMU | Angles plateforme | `/truck/hopper/platform_pose` |
| Collision drone | LiDAR scan plan | Détection approche drone | `/truck/hopper/drone_detected` |
| Température | TCPT | Détection feu | `/truck/hopper/temperature` |

---

### 1.5 Plateforme stabilisée pour dépôt en mouvement

#### 1.5.1 Principe de stabilisation

Le système maintient un plan horizontal malgré :
- Vibrations du chassis (route)
- Inclinaison transversale (virage)
- Accélération/décélération

#### Architecture de contrôle

```
┌──────────────────────────────────────────────────────────────────┐
│              SYSTÈME STABILISATION PLATEFORME                    │
├──────────────────────────────────────────────────────────────────┤
│                                                                   │
│   ┌──────────────┐                                               │
│   │  IMU (x2)    │──▶ [Filtre Kalman] ──▶ [Contrôle]            │
│   │ Plateforme   │                       PID                     │
│   └──────────────┘                              │                 │
│                                                 ▼                 │
│   ┌──────────────┐                       ┌──────────────┐         │
│   │  Capteur     │──────▶ Compensation ◀──│  Vérins      │         │
│   │  inclinaison │                       │  hydrauliques│         │
│   └──────────────┘                       │  (x4)        │         │
│                                           └──────────────┘         │
│                                                                   │
│   PERFORMANCES:                                                   │
│   - Temps de réponse: < 50ms                                     │
│   - Précision angulaire: ±0.5°                                   │
│   - Damping vibrations: 80% @ 10Hz                               │
└──────────────────────────────────────────────────────────────────┘
```

#### 1.5.2 Caractéristiques techniques

| Paramètre | Spécification |
|-----------|---------------|
| Degrees of Freedom | 2 (tangage + roulis) |
| Course vérins | ±150 mm |
| Force par vérin | 5 000 N |
| Précision position | ±2 mm |
| Fréquence control | 200 Hz |
| Source énergie | Hydraulique indépendant (10 kW) |

---

### 1.6 Compacteur

#### Types et sélection

| Type | Capacité | Consommation | Recommandation |
|------|----------|--------------|----------------|
| Vibrant | 15-20 m³/h | 15 kW | Usage standard |
| À vis | 10-15 m³/h | 25 kW | Déchets secs |
| Combiné | 18-25 m³/h | 30 kW | Variété déchets |

#### Caractéristiques compacteur vibrant

```
┌────────────────────────────────────────────────────────────────┐
│                     COMPACTEUR VIBRANT                          │
├────────────────────────────────────────────────────────────────┤
│                                                                 │
│   Entrée déchets ──▶ ┌──────────────────┐ ──▶ Sortie benne    │
│                      │   Plaque vibrante │                      │
│                      │   (600×800 mm)    │                      │
│                      │   Fréquence:     │                      │
│                      │   30-50 Hz       │                      │
│                      └──────────────────┘                      │
│                                                                 │
│   Contrôle: Pression hydraulique variable                      │
│   ROS2: /truck/compactor/cmd (Float32, 0-100%)                  │
│   ROS2: /truck/compactor/status (String, "idle/running/error")│
└────────────────────────────────────────────────────────────────┘
```

| Paramètre | Valeur |
|-----------|--------|
| Force vibrante | 40 000 N |
| Course | 50 mm |
| Fréquence | 30-50 Hz (ajustable) |
| Alimentation | Hydraulique 20 kW |
| Niveau sonore | < 85 dB(A) |

---

### 1.7 Alimentation électrique

#### 1.7.1 Architecture électrique

```
┌─────────────────────────────────────────────────────────────────┐
│                   ARCHITECTURE ÉLECTRIQUE                       │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│   ┌──────────────┐          ┌──────────────┐                    │
│   │  Batterie    │          │  Batterie    │                    │
│   │  Traction    │          │  Auxiliaire  │                    │
│   │  (LiFePO4)   │          │  (LiFePO4)   │                    │
│   │  400V / 200kWh│          │  24V / 200Ah │                    │
│   └───────┬──────┘          └───────┬──────┘                    │
│           │                         │                             │
│           ▼                         ▼                             │
│   ┌──────────────┐          ┌──────────────┐                    │
│   │   Inverter   │          │   DC-DC      │                    │
│   │   (Moteur)   │          │   Converter  │                    │
│   └───────┬──────┘          └───────┬──────┘                    │
│           │                         │                             │
│           └────────────┬────────────┘                             │
│                        │                                          │
│   ┌───────────────────┼───────────────────┐                       │
│   │              BUS 24V                  │                       │
│   │  ┌─────────┐ ┌─────────┐ ┌─────────┐  │                       │
│   │  │ Capteurs│ │ Calcula.│ │ Action- │  │                       │
│   │  │         │ │         │ │ neurs   │  │                       │
│   │  └─────────┘ └─────────┘ └─────────┘  │                       │
│   └───────────────────────────────────────┘                       │
│                        │                                          │
│   ┌───────────────────┴───────────────────┐                       │
│   │      UPS (Alimentation secours)      │                       │
│   │      Capacitor + batterie backup      │                       │
│   └───────────────────────────────────────┘                       │
└─────────────────────────────────────────────────────────────────┘
```

#### 1.7.2 Balance de puissance

| Sous-système | Puissance moyenne | Puissance pointe |
|--------------|-------------------|------------------|
| Propulsion | 150 kW | 400 kW |
| Capteurs | 500 W | 800 W |
| Calculateurs | 300 W | 500 W |
| Trémie/Compacteur | 10 kW | 30 kW |
| Stabilisation | 5 kW | 10 kW |
| HVAC/Cabine | 3 kW | 5 kW |
| **Total** | **~170 kW** | **~450 kW** |

#### 1.7.3 Gestion BMS

```yaml
# ROS2 BMS Interface
bms:
  topic_publish: /truck/bms/status
  topic_subscribe: /truck/bms/command
  
  parameters:
    soc_warning: 20%       # Alerte niveau faible
    soc_critical: 10%     # Mode dégradé
    temperature_max: 60°C # Démarrage limité
    voltage_min: 320V     # Coupure propulsion
    voltage_max: 420V     # Limite charge
    
  services:
    - /truck/bms/get_state
    - /truck/bms/reset_faults
    - /truck/bms/set_charge_mode
```

---

### 1.8 Systèmes de sécurité

#### 1.8.1 Niveaux de sécurité

| Niveau | Déclencheur | Action | Temps réponse |
|--------|-------------|--------|---------------|
| **1 - Avertissement** | Obstacle 100-50m | Alerte sonore/visuelle | < 100ms |
| **2 - Ralentissement** | Obstacle 50-20m | Décélération 0.5 m/s² | < 200ms |
| **3 - Arrêt doux** | Obstacle < 20m | Décélération 1.5 m/s² | < 300ms |
| **4 - Arrêt urgenc** | Collision imminente / E-stop | Freinage max | < 50ms |

#### 1.8.2 Composants de sécurité

| Système | Composant | Spécification | Redondance |
|---------|-----------|---------------|------------|
| E-Stop | Bouton physique | IP67, mushroom head | x2 (cabine + ext) |
| E-Stop | ROS2 topic | `/system/emergency_stop` | Software |
| Freinage | iBooster | Primaire | + Hydraulique secours |
| Direction | EPS | Primaire | + Hydraulique secours |
| Capteurs critiques | LiDAR | Redondance 360° | x2 |
| Alimentation | UPS | 30 min backup | Capacitor + bat |
| Communication | LTE/5G |heartbeat 1Hz | Satellite backup |

#### 1.8.3 Barrières et protection

```
┌─────────────────────────────────────────────────────────────────┐
│                 PROTECTION PHYSIQUE                             │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│   [Barrière] ──▶ Detection ──▶ Arret progressif                │
│      │              │                                            │
│      │              ▼                                            │
│      │       ┌──────────────┐                                    │
│      │       │  Capteurs    │                                    │
│      │       │  barrières   │                                    │
│      │       │  (laser)      │                                    │
│      │       └──────────────┘                                    │
│      │              │                                            │
│      └──────────────┼─────────────────────────────────────────  │
│                      │                                           │
│         [Zone de sécurité: 3m autour véhicule]                  │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

| Barrière | Localisation | Type |
|----------|--------------|------|
| Avant | Pare-chocs | Laser scanner (SICK safety) |
| Latéral | Portes | Capteur capacitive |
| Arrière | Trémie | Lumière lumière + cellule |
| Haut | Cabine | Pas (passagers) |

---

## 3. Partie 2 — Architecture logicielle ROS2

### 2.1 Nodes ROS2

#### Vue d'ensemble des nodes

```
┌─────────────────────────────────────────────────────────────────────────────────┐
│                           GRAPHE ROS2 CAMION AUTONOME                          │
├─────────────────────────────────────────────────────────────────────────────────┤
│                                                                                  │
│  ┌─────────────┐   ┌─────────────┐   ┌─────────────┐   ┌─────────────┐         │
│  │ sensor_bridge│   │ perception  │   │ localisation│   │  planning   │         │
│  │             │   │             │   │             │   │             │         │
│  │ - LiDAR     │   │ - Filtrage  │   │ - EKF/AMCL  │   │ - Trajectory│         │
│  │ - Caméra    │   │ - Fusion    │   │ - GPS RTK   │   │ -prediction │         │
│  │ - Radar     │   │ - Tracking  │   │ - Odometry  │   │ -path planning         │
│  └──────┬──────┘   └──────┬──────┘   └──────┬──────┘   └──────┬──────┘         │
│         │                 │                 │                 │                 │
│         └─────────────────┼─────────────────┼─────────────────┘                 │
│                           │                 │                                    │
│                    ┌──────┴──────┐   ┌──────┴──────┐                             │
│                    │  decision   │   │  controller │                             │
│                    │             │   │             │                             │
│                    │ - FSM       │   │ - trajectory│                             │
│                    │ -风险管理   │   │ - tracking │                             │
│                    └──────┬──────┘   └──────┬──────┘                             │
│                           │                 │                                    │
│         ┌────────────────┼─────────────────┼────────────────┐                    │
│         │                │                 │                │                    │
│   ┌─────┴─────┐    ┌─────┴─────┐    ┌─────┴─────┐    ┌─────┴─────┐              │
│   │ rendezvous│    │ hopper_   │    │ backend_   │    │ diagnostics│             │
│   │ manager   │    │ manager   │    │ interface  │    │            │             │
│   │           │    │           │    │            │    │            │             │
│   │ - Drone   │    │ - Niveau  │    │ - MQTT     │    │ - Health   │             │
│   │   comm    │    │ - Compact │    │ - REST API │    │ - Logging  │             │
│   └───────────┘    └───────────┘    └───────────┘    └────────────┘              │
│                                                                                  │
└─────────────────────────────────────────────────────────────────────────────────┘
```

#### Liste détaillée des nodes

| Node | Package ROS2 | Responsabilité | Fréquence |
|------|--------------|-----------------|-----------|
| `sensor_bridge` | `truck_sensors` | Bridge CAN/UDP → ROS2 topics | 10-100 Hz |
| `perception` | `truck_perception` | Fusion multi-capteurs, détection obstacles | 20 Hz |
| `localization` | `truck_localization` | Estimation pose (EKF + AMCL) | 50 Hz |
| `trajectory_predictor` | `truck_planning` | Prédiction trajectories 30-120s | 10 Hz |
| `planning` | `truck_planning` | Planification chemin, vitesse | 5 Hz |
| `controller` | `truck_control` | Contrôle longitudinal/latéral | 50 Hz |
| `rendezvous_manager` | `truck_drone` | Gestion communication drone | 10 Hz |
| `hopper_manager` | `truck_hopper` | Contrôle trémie, compacteur | 20 Hz |
| `risk_manager` | `truck_safety` | Supervision sécurité, E-stop | 100 Hz |
| `backend_interface` | `truck_comm` | Communication backend | 1-10 Hz |
| `diagnostics` | `truck_diagnostics` | Monitoring santé système | 1 Hz |

---

### 2.2 Topics, services et actions

#### 2.2.1 Topics principaux

| Topic | Type ROS2 | Fréquence | Node émetteur | Node récepteur |
|-------|-----------|-----------|---------------|----------------|
| **Localisations & Perception** |||||
| `/vehicle/pose` | geometry_msgs/PoseStamped | 50 Hz | localization | planning, controller |
| `/vehicle/odom` | nav_msgs/Odometry | 50 Hz | localization | controller |
| `/perception/obstacles` | perception_msgs/ObstacleArray | 20 Hz | perception | planning, controller |
| `/perception/objects` | perception_msgs/ObjectArray | 20 Hz | perception | rendezvous_manager |
| **Contrôle** |||||
| `/control/velocity_cmd` | geometry_msgs/Twist | 50 Hz | controller | VCU |
| `/control/steering_cmd` | std_msgs/Float32 | 50 Hz | controller | VCU |
| `/control/throttle_cmd` | std_msgs/Float32 | 50 Hz | controller | VCU |
| `/control/brake_cmd` | std_msgs/Float32 | 50 Hz | controller, risk_manager | VCU |
| **Navigation** |||||
| `/planning/trajectory` | nav_msgs/Path | 5 Hz | planning | controller |
| `/planning/path` | nav_msgs/Path | 5 Hz | planning | controller |
| `/planning/trajectory_predicted` | truck_msgs/TrajectoryPredicted | 10 Hz | trajectory_predictor | backend |
| **Drone & Trémie** |||||
| `/drone/rendezvous_request` | drone_msgs/RendezvousRequest | Event | rendezvous_manager | backend |
| `/drone/rendezvous_status` | drone_msgs/RendezvousStatus | 10 Hz | rendezvous_manager | drone |
| `/drone/approach_vector` | geometry_msgs/TwistStamped | 20 Hz | rendezvous_manager | drone |
| `/hopper/state` | truck_msgs/HopperState | 20 Hz | hopper_manager | diagnostics |
| `/hopper/level` | std_msgs/Float32 | 5 Hz | hopper_manager | backend |
| **Sécurité & Diagnostic** |||||
| `/safety/emergency_stop` | std_msgs/Bool | Event | risk_manager | ALL |
| `/safety/risk_level` | truck_msgs/RiskLevel | 10 Hz | risk_manager | ALL |
| `/diagnostics/system` | diagnostic_msgs/DiagnosticArray | 1 Hz | diagnostics | backend |

#### 2.2.2 Services

| Service | Type | Fonction |
|---------|------|----------|
| `/system/start_mission` | `truck_srv/StartMission` | Démarrer mission autonome |
| `/system/stop_mission` | `truck_srv/StopMission` | Arrêter mission (maintenance) |
| `/system/pause_mission` | `truck_srv/PauseMission` | Pause temporaire |
| `/control/engage_autonomy` | `truck_srv/SetAutonomy` | Activer conduite autonome |
| `/control/disengage` | `truck_srv/SetAutonomy` | Désactiver autonomie (manuel) |
| `/truck/hopper/open` | `truck_srv/HopperControl` | Ouvrir trémie pour drone |
| `/truck/hopper/close` | `truck_srv/HopperControl` | Fermer trémie |
| `/truck/hopper/compact` | `truck_srv/CompactControl` | Activer compacteur |
| `/truck/dump_payload` | `truck_srv/DumpPayload` | Vider benne (point déchargement) |
| `/sensors/calibrate` | `truck_srv/Calibrate` | Calibrer capteurs |
| `/backend/sync_data` | `truck_srv/SyncData` | Synchroniser données backend |

#### 2.2.3 Actions

| Action | Type | But | Timeout |
|--------|------|-----|---------|
| `/navigation/follow_trajectory` | `nav_msgs/FollowPathAction` | Suivre chemin planifié | 300s |
| `/drone/execute_rendezvous` | `drone_msgs/RendezvousAction` | Exécuter dépôt drone | 120s |
| `/safety/emergency_stop` | `actionlib/SimpleActionClient` | Arrêt d'urgence | 5s |
| `/truck/dump_and_compact` | `truck_msgs/DumpAction` | Vider + compacter | 180s |

---

### 2.3 Navigation en mouvement continu

#### 2.3.1 Principe

Le camion ne s'arrête jamais. La navigation doit gérer :
- **Waypoints dynamiques** : Points de passage mis à jour en temps réel
- **Vitesse variable** : Adaptation continue selon obstacle/trafic
- **Zone de dépôt** : Pas d'arrêt, le drone approche un camion en mouvement
- **Point déchargement** : Arrêt uniquement si nécessaire (maintenance/urgence)

#### 2.3.2 Stratégie de vitesse

```
    VITESSE (km/h)
        ▲
    80  ┤                    ══════════════ CROISIÈRE
        │               ═══════
    60  ┤          ══════
        │     ═════
    40  ┤  ════         ──────────────── APPROCHE DRONE
        │      ────────
    20  ┤ ────              ════════════════ DÉPÔT
        │        ══════════
     0  ┼──────────────────────────────────────────────────▶ TEMPS
         │      │          │        │           │
         T0   T1         T2        T3          T4
         
    T0-T1: Croisière vers zone drone
    T1-T2: Décélération approche (maintenir mobilité)
    T2-T3: Vitesse dépôt stable
    T3-T4: Reprise croisière
```

#### 2.3.3 Contrôle longitudinal

```python
# Pseudo-code: controller_node
class LongitudinalController:
    def __init__(self):
        self.pid = PID(kp=1.0, ki=0.1, kd=0.05)
        
    def compute_throttle(self, target_velocity, current_velocity, 
                        obstacle_distance, risk_level):
        # Ajuster selon risque
        if obstacle_distance < 50:
            target_velocity = min(target_velocity, 30)
        if obstacle_distance < 20:
            target_velocity = min(target_velocity, 10)
            
        # Facteur risque (0-1)
        speed_factor = 1.0 - (risk_level * 0.7)
        target_velocity *= speed_factor
        
        error = target_velocity - current_velocity
        throttle = self.pid.compute(error)
        return clamp(throttle, -1.0, 1.0)  # -1 =frein, 1 = throttle
```

---

### 2.4 Prédiction de trajectoire (30–120 s)

#### 2.4.1 Objectif

Prédire les positions futures du camion pour :
- **Communication drone** : Informer le drone de la trajectoire prévue
- **Planification backend** : Anticiper les points de rencontre
- **Gestion的能量** : Estimer consommation future

#### 2.4.2 Architecture prédiction

```
┌─────────────────────────────────────────────────────────────────┐
│              MODULE PRÉDICTION TRAJECTOIRE                      │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  ┌──────────────────────────────────────────────────────────┐   │
│  │                  ENTRÉES                                 │   │
│  │  - Pose actuelle (/vehicle/pose)                         │   │
│  │  - Vitesse actuelle (/vehicle/odom)                       │   │
│  │  - Trajectoire planned (/planning/trajectory)            │   │
│  │  - Cartographie HD (/map)                                 │   │
│  │  - État traffic temps réel (backend)                     │   │
│  └──────────────────────────────────────────────────────────┘   │
│                           │                                     │
│                           ▼                                     │
│  ┌──────────────────────────────────────────────────────────┐   │
│  │              PRÉDICTEUR                                    │   │
│  │                                                           │   │
│  │  Modèle: Physics-based + ML (LSTM)                        │   │
│  │                                                           │   │
│  │  Horizon: 30s (court terme) ───────────▶ 120s (long terme)│  │
│  │  Résolution: 1s                                           │   │
│  │  Sorties: 90-120 points de trajectoire                   │   │
│  └──────────────────────────────────────────────────────────┘   │
│                           │                                     │
│                           ▼                                     │
│  ┌──────────────────────────────────────────────────────────┐   │
│  │                  SORTIES                                   │   │
│  │  /planning/trajectory_predicted                          │   │
│  │  Type: truck_msgs/TrajectoryPredicted                    │   │
│  │  Contient: timestamp, positions[], velocities[], headings │   │
│  └──────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────┘
```

#### 2.4.3 Format message

```yaml
# truck_msgs/TrajectoryPredicted
Header:
  stamp: time
  frame_id: map
trajectory_id: string      # UUID unique
horizon_seconds: float     # 30-120
resolution_seconds: float  # 1.0
points:
  - header:
      stamp: time
    pose:
      position: {x: float, y: float, z: float}
      orientation: {x, y, z, w}
    velocity_mps: float
    acceleration_mps2: float
    curvature: float
confidence: float          # 0-1
generated_at: time
```

---

### 2.5 Gestion des rendez-vous drones

#### 2.5.1 Protocole de communication

```
┌─────────────────────────────────────────────────────────────────┐
│              PROTOCOLE RENDEZ-VOUS DRONE                        │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│   CAMION                          DRONE                         │
│     │                                │                           │
│     │  1. BROADCAST position         │                           │
│     │◀───────────────────────────────│                           │
│     │                               │                           │
│     │  2. RFP (Request For Pickup)  │                           │
│     │───────────────────────────────▶│                           │
│     │                               │                           │
│     │  3. ACCEPT / REJECT           │                           │
│     │◀───────────────────────────────│                           │
│     │                               │                           │
│     │  4. EXCHANGE trajectories      │                           │
│     │◀───────────────────────────────│                           │
│     │                               │                           │
│     │  5. SYNC approche             │                           │
│     │◀───────────────────────────────│                           │
│     │                               │                           │
│     │  6. CONFIRM dépot              │                           │
│     │───────────────────────────────▶│                           │
│     │                               │                           │
└─────────────────────────────────────────────────────────────────┘
```

#### 2.5.2 États machine rendez-vous

| État | Description | Vitesse truck | Actions |
|------|-------------|---------------|---------|
| `IDLE` | En attente | Variable | Écouter RFP |
| `RFP_SENT` | Requête envoyée | Maintenir | Attendre réponse |
| `APPROACHING` | Drone en approche | 20-40 km/h | Calculer vecteur |
| `SYNCING` | Synchronisation position | 10-25 km/h | Stabiliser plateforme |
| `DEPOSITING` | Dépôt en cours | 10-25 km/h | Surveiller approche |
| `COMPLETE` | Dépôt terminé | Reprendre | Confirmer au drone |
| `ABORT` | Échec | Reprendre | Alerter backend |

#### 2.5.3 Gestion de l'approche

```python
# Pseudo-code: compute approach vector
def compute_approach_vector(drone_position, truck_pose, truck_velocity):
    # Position relative
    relative_pos = drone_position - truck_pose.position
    
    # Vecteur vitesse truck (projection sur plan horizontal)
    truck_velocity_2d = Vector2(truck_velocity.x, truck_velocity.y)
    
    # Point de rendez-vous devant le camion
    rendezvous_point = truck_pose.position + truck_velocity_2d.normalized() * 5.0
    
    # Vecteur d'approche (drone → truck)
    approach_vector = rendezvous_point - drone_position
    
    # Ajuster selon vitesse relative
    approach_vector = approach_vector + (drone_velocity - truck_velocity_2d) * 2.0
    
    return approach_vector.normalize()
```

---

### 2.6 Gestion de la trémie

#### 2.6.1 Machine à états

```
┌─────────────────────────────────────────────────────────────────┐
│                  ÉTATS GESTION TRÉMIE                            │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│    ┌─────────┐                                                  │
│    │  CLOSED │◀─────────────────────────────────┐              │
│    └────┬────┘                                  │              │
│         │ close_cmd                             │              │
│         ▼                                        │              │
│    ┌─────────┐    open_cmd    ┌─────────┐       │              │
│    │CLOSING  │───────────────▶│ OPENING │       │              │
│    └────┬────┘                └────┬────┘       │              │
│         │                          │              │              │
│         ▼                          ▼              │              │
│    ┌─────────┐                 ┌─────────┐        │              │
│    │ WAITING │◀────────────────│ READY   │────────┘              │
│    │(dock ok)│    deposit_done │         │                       │
│    └────┬────┘                 └─────────┘                       │
│         │                                                       │
│         ▼                                                       │
│    ┌─────────┐                                                 │
│    │COMPACTING│ ◀───────────────────┐                          │
│    └────┬────┘                       │                          │
│         │ compact_cmd                │                          │
│         ▼                           │                          │
│    ┌─────────┐                       │                          │
│    │ DUMPING │───────────────────────┘                          │
│    └─────────┘      (après déchargement)                        │
└─────────────────────────────────────────────────────────────────┘
```

#### 2.6.2 Topics et services trémie

| Topic/Service | Type | Description |
|---------------|------|-------------|
| `/hopper/state` | `truck_msgs/HopperState` | État actuel trémie |
| `/hopper/level` | `std_msgs/Float32` | Niveau remplissage (0-100%) |
| `/hopper/weight` | `std_msgs/Float32` | Poids contenu (kg) |
| `/hopper/platform_control` | `truck_msgs/PlatformControl` | Commande plateforme stabilisée |
| `/hopper/open` | Service | Ouvrir trémie |
| `/hopper/close` | Service | Fermer trémie |
| `/hopper/start_compact` | Service | Démarrer compacteur |
| `/hopper/stop_compact` | Service | Arrêter compacteur |

---

### 2.7 Gestion des risques

#### 2.7.1 Matrice des risques

| Risque | Probabilité | Gravité | Mitigation |
|--------|-------------|---------|------------|
| Perte communication drone | Moyenne | Haute | Buffer trajectoire, communication radio redundante |
| Collision | Faible | Critique | Multi-niveau arrêt, barrières |
| Panne batterie | Très faible | Critique | BMS conservateur,range reserve 20% |
| Dérive trajectoire | Moyenne | Moyenne | Vérification continue, replanification |
| Perte GPS | Faible | Haute | IMU odométrique, AMCL backup |
| Surremplissage trémie | Moyenne | Moyenne | Capteurs niveau, alerte seuils |
| Incendie | Très faible | Critique | Détection température, extincteur auto |

#### 2.7.2 Supervision sécurité

```
┌─────────────────────────────────────────────────────────────────┐
│              GESTIONNAIRE RISQUES (risk_manager)               │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│   ┌──────────────┐                                               │
│   │   MONITOR    │ ◀─── Capteurs (LiDAR, Cam, Radar)             │
│   │   ENTRÉES    │ ◀─── Topics ROS2 (localization, perception)  │
│   └──────┬───────┘ ◀─── Communication (backend, drone)           │
│          │                                                       │
│          ▼                                                       │
│   ┌──────────────┐                                               │
│   │   ANALYSE    │                                               │
│   │   RISQUES    │                                               │
│   │              │                                               │
│   │ - Collision  │                                               │
│   │ - Comms      │                                               │
│   │ - Trajectory │                                               │
│   │ - Hardware   │                                               │
│   └──────┬───────┘                                               │
│          │                                                       │
│          ▼                                                       │
│   ┌──────────────┐                                               │
│   │   DÉCISION   │                                               │
│   │              │                                               │
│   │ Level 0: OK  │ ──▶ Continuer                                 │
│   │ Level 1:     │ ──▶ Alerter                                   │
│   │ Level 2:     │ ──▶ Ralentir                                   │
│   │ Level 3:     │ ──▶ Arrêt doux                                │
│   │ Level 4:     │ ──▶ URGENCE STOP                              │
│   └──────┬───────┘                                               │
│          │                                                       │
│          ▼                                                       │
│   ┌──────────────┐                                               │
│   │   ACTION     │ ───▶ /safety/emergency_stop                  │
│   │              │ ───▶ /control/brake_cmd                       │
│   │              │ ───▶ /planning/pause                          │
│   │              │ ───▶ backend/alerte                            │
│   └──────────────┘                                               │
└─────────────────────────────────────────────────────────────────┘
```

---

### 2.8 Interface backend

#### 2.8.1 Protocole de communication

| Canal | Protocole | Fréquence | Données |
|-------|-----------|-----------|---------|
| Commandes | MQTT / TLS 1.3 | Event + 1 Hz heartbeat | Mission, params |
| Télémétrie | WebSocket / TLS | 10 Hz | Position, vitesse, état |
| Fichiers | REST API / HTTPS | Upon request | Logs, diagnostics |
| Trajectoire | MQTT | 10 Hz | Prédiction future |

#### 2.8.2 Messages backend

```json
{
  "truck_id": "TRUCK-001",
  "timestamp": "2024-01-15T10:30:00Z",
  "location": {
    "lat": 45.5017,
    "lon": -73.5673,
    "altitude": 15.2
  },
  "velocity_kmh": 45.3,
  "heading_deg": 127.5,
  "mission_state": "CRUISING",
  "autonomy_engaged": true,
  "battery_soc_pct": 78,
  "hopper_level_pct": 45,
  "risk_level": 0,
  "next_rendezvous_s": 120,
  "trajectory_predicted": [
    {"x": 1234.5, "y": 567.8, "t": "+10s"},
    {"x": 1235.2, "y": 568.9, "t": "+20s"}
  ]
}
```

#### 2.8.3 Commandes backend

```json
{
  "command": "START_MISSION",
  "truck_id": "TRUCK-001",
  "params": {
    "route_id": "ROUTE-A1",
    "target_speed_kmh": 50,
    "hopper_max_load_kg": 5000
  },
  "timestamp": "2024-01-15T10:30:00Z"
}
```

---

## 4. Schéma synoptique

```
┌──────────────────────────────────────────────────────────────────────────────────────────────┐
│                                   SCHÉMA SYSTÈME COMPLET                                      │
├──────────────────────────────────────────────────────────────────────────────────────────────┤
│                                                                                              │
│    ┌──────────────────────────────────────────────────────────────────────────────────────┐  │
│    │                                 BACKEND / CLOUD                                      │  │
│    │   ┌────────────┐   ┌────────────┐   ┌────────────┐   ┌────────────┐                 │  │
│    │   │  Mission   │   │  Trafic   │   │  Analytics│   │  Fleet     │                 │  │
│    │   │  Manager   │   │  Provider │   │  Dashboard│   │  Manager   │                 │  │
│    │   └─────┬──────┘   └─────┬──────┘   └─────┬──────┘   └─────┬──────┘                 │  │
│    │         │                │                │                │                        │  │
│    └─────────┼────────────────┼────────────────┼────────────────┼────────────────────────┘  │
│              │                │                │                │                         │
│              │ MQTT/TLS       │                │                │                         │
│              ▼                ▼                ▼                ▼                         │
│    ┌──────────────────────────────────────────────────────────────────────────────────────┐   │
│    │                          INTERFACE BACKEND (truck_comm)                           │   │
│    │                          /backend_interface node                                   │   │
│    └─────────────────────────────────────┬──────────────────────────────────────────────┘   │
│                                            │                                                │
│    ┌──────────────────────────────────────┼──────────────────────────────────────────┐   │
│    │                              CENTRE DE CONTRÔLE ROS2                                │   │
│    │                                                                                    │   │
│    │  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐              │   │
│    │  │ perception  │  │localisation │  │  planning   │  │ trajectory_ │              │   │
│    │  │   node      │  │    node     │  │    node     │  │ predictor   │              │   │
│    │  └──────┬──────┘  └──────┬──────┘  └──────┬──────┘  └──────┬──────┘              │   │
│    │         │                │                │                │                     │   │
│    │  ┌──────┴────────────────┴────────────────┴────────────────┴──────┐               │   │
│    │  │                        decision / controller                     │               │   │
│    │  │                          (FSM + contrôle)                        │               │   │
│    │  └──────┬────────────────┬────────────────┬────────────────┬──────┘               │   │
│    │         │                │                │                │                     │   │
│    │  ┌──────┴──────┐  ┌──────┴──────┐  ┌──────┴──────┐  ┌──────┴──────┐              │   │
│    │  │ rendezvous_ │  │  hopper_    │  │risk_manager │  │diagnostics  │              │   │
│    │  │  manager    │  │  manager    │  │             │  │             │              │   │
│    │  └─────────────┘  └─────────────┘  └─────────────┘  └─────────────┘              │   │
│    │                                                                                    │   │
│    └────────────────────────────────────────────────────────────────────────────────────┘   │
│                                            │                                                │
│    ┌──────────────────────────────────────┼──────────────────────────────────────────────┐  │
│    │                          COUCHE CAPTEURS & ACTIONNEURS                             │  │
│    │                                                                                    │  │
│    │   CAPTEURS                    │                    ACTIONNEURS                     │  │
│    │  ┌────────┐  ┌────────┐       │               ┌──────────┐  ┌──────────┐          │  │
│    │  │ LiDAR  │  │Cameras │       │               │ Direction│  │ Freinage │          │  │
│    │  └────────┘  └────────┘       │               │   (EPS)  │  │(iBooster)│          │  │
│    │  ┌────────┐  ┌────────┐       │               └──────────┘  └──────────┘          │  │
│    │  │ Radar  │  │ GPS    │       │               ┌──────────┐  ┌──────────┐          │  │
│    │  └────────┘  └────────┘       │               │ Propulsion│  │  Trémie  │          │  │
│    │  ┌────────┐  ┌────────┐       │               │ (Moteur)  │  │Compacteur│          │  │
│    │  │  IMU   │  │ Encodeurs     │               └──────────┘  └──────────┘          │  │
│    │  └────────┘  └────────┘       │               ┌──────────┐  ┌──────────┐          │  │
│    │                               │               │Platforme │  │Stabilisat│          │  │
│    │                               │               │stabilisée│  │ion       │          │  │
│    └───────────────────────────────┴───────────────┴──────────┴──────────┴──────────┘  │
│                                            │                                                │
│                                            ▼                                                │
│    ┌─────────────────────────────────────────────────────────────────────────────────────┐ │
│    │                         VÉHICULE PHYSIQUE                                            │ │
│    │    ┌─────────────────────────────────────────────────────────────────────────┐     │ │
│    │    │  ┌─────┐        ┌──────────┐        ┌────────┐        ┌──────────┐      │     │ │
│    │    │  │Cabine│──────▶│ Capteurs │──────▶│ Calcul │──────▶│Actionneurs│      │     │ │
│    │    │  └─────┘        │ embarqués│        │ Linux  │        │           │      │     │ │
│    │    │                 └──────────┘        │ x86-64 │        └──────────┘      │     │ │
│    │    │                                   └────────┘                             │     │ │
│    │    └─────────────────────────────────────────────────────────────────────────┘     │ │
│    │                                                                                     │ │
│    │    ┌─────────────┐   ┌─────────────┐   ┌─────────────┐   ┌─────────────┐          │ │
│    │    │  Caméra     │   │  Trémie +   │   │  Compacteur│   │  Plateforme │          │ │
│    │    │ 360°/Thermo│   │  Bénne      │   │  Vibrant   │   │  Stabilisée │          │ │
│    │    └─────────────┘   └─────────────┘   └─────────────┘   └─────────────┘          │ │
│    └───────────────────────────────────────────────────────────────────────────────────┘ │
└──────────────────────────────────────────────────────────────────────────────────────────────┘
```

---

## 5. Matrice de traçabilité exigences

| Exigence | Node(s) responsable(s) | Topic/Service | Validation |
|----------|-------------------------|---------------|------------|
| **Le camion ne s'arrête jamais** | controller, planning | Vitesse min > 0 en conditions normales | Logique FSM |
| **Réception drones en vol** | rendezvous_manager | `/drone/rendezvous_*` | Simulation + test |
| **Navigation autonome** | localisation, planning, controller | `/vehicle/pose` → `/control/*` | Test circuit |
| **Détection obstacles** | perception | `/perception/obstacles` | Tests obstacle |
| **Stabilisation plateforme** | hopper_manager | `/hopper/platform_control` | Mesure angulaire |
| **Communication backup** | backend_interface | MQTT heartbeat | Test coupure |
| **Arrêt urgence** | risk_manager | `/safety/emergency_stop` | Test réel |
| **Prédiction 30-120s** | trajectory_predictor | `/planning/trajectory_predicted` | Validation offline |
| **Compactage** | hopper_manager | `/hopper/start_compact` | Test charge |
| **Diagnostics** | diagnostics | `/diagnostics/system` | Alertes seuils |

---

## Annexe: Packages ROS2 recommandés

| Package | Source | Fonction |
|---------|--------|----------|
| `navigation2` | ROS2 community | Navigation stack |
| `apollo_msgs` | Apollo | Messages perception |
| `ouster_ros` | Ouster | LiDAR |
| `zed_ros2_wrapper` | Stereolabs | Caméra stéréo |
| `continental_ars540` | (custom) | Radar |
| `robot_localization` | ROS2 community | EKF fusion |
| `behavior_tree` | ROS2 community | FSM comportementale |

---

*Document généré selon les contraintes : camion NEVER-STOP, réceptif drones, ROS2*