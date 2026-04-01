# Architecture technologique complète

## 1. Vue d'ensemble du système

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                              BACKEND CLOUD                                   │
│  ┌─────────────┐   ┌─────────────┐   ┌─────────────┐   ┌─────────────┐    │
│  │   Kafka     │   │  PostgreSQL │   │   Redis     │   │  Grafana    │    │
│  │ (Events)    │   │ (Metrics)   │   │  (Cache)    │   │ (Dashboards)│    │
│  └─────────────┘   └─────────────┘   └─────────────┘   └─────────────┘    │
│           ▲                 ▲                 ▲                            │
│           │                 │                 │                            │
│  ┌────────┴─────────────────┴─────────────────┴────────┐                   │
│  │              API Gateway (gRPC + REST + MQTT)       │                   │
│  └──────────────────────────────────────────────────────┘                   │
└─────────────────────────────────────────────────────────────────────────────┘
                                      ▲
                                      │ TLS/mTLS
                                      ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                            FLOTTE DE DRONES                                  │
│  ┌─────────┐   ┌─────────┐   ┌─────────┐   ┌─────────┐                    │
│  │ Drone 1 │   │ Drone 2 │   │ Drone 3 │   │ Drone N │                    │
│  │ (ROS2)  │   │ (ROS2)  │   │ (ROS2)  │   │ (ROS2)  │                    │
│  └─────────┘   └─────────┘   └─────────┘   └─────────┘                    │
└─────────────────────────────────────────────────────────────────────────────┘
                          ▲                    ▲
                          │   DDS (Intra-fleet) │     WIFI/LTE
                          │                    ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                          CAMION-BENNE AUTONOME                              │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │                     ROS2 DDS Domain                                 │   │
│  │  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌────────────────────┐  │   │
│  │  │ Nav2    │  │ Planner  │  │ Perception│  │ Mission Controller │  │   │
│  │  │         │  │          │  │          │  │                    │  │   │
│  │  └──────────┘  └──────────┘  └──────────┘  └────────────────────┘  │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────────────────┘
                          ▲
                          │ gRPC/MQTT
                          ▼
    ┌──────────────────────────────────────────────────────┐
    │                   APPLICATION MOBILE                   │
    │  ┌──────────┐  ┌──────────┐  ┌──────────┐            │
    │  │  Flutter │  │  Redux   │  │  gRPC    │            │
    │  │  App    │  │  State   │  │  Client  │            │
    │  └──────────┘  └──────────┘  └──────────┘            │
    └──────────────────────────────────────────────────────┘
```

---

## 2. Choix technologiques détaillés

### 2.1 ROS2 (Robot Operating System 2)

| Version | Statut | Utilisation recommandée |
|---------|--------|------------------------|
| **Humble Hawksbill** (2022) | LTS actif | Production - support jusqu'en 2027 |
| Jazzy Jalisco (2024) | Actif | Évaluation pour migration future |

**Justification** :
- **Middleware DDS intégré** : communication native entre nœuds
- **Quality of Service (QoS)** : contrôle fin de la fiabilité, latence, bande passante
- **Architecture décentralisée** : pas de master, tolérance aux pannes
- **Support multi-plateforme** : Linux, Windows, macOS,'embarqué

**Composants ROS2 utilisés** :
- `rclpy` / `rclcpp` : nœuds Python et C++
- `nav2` : navigation autonome
- `ros2_control` : abstraction hardware
- `sensor_msgs`, `geometry_msgs`, `std_msgs` : messages standard

### 2.2 DDS (Data Distribution Service)

| Implémentation | Type | Latence typique | Usage |
|----------------|------|-----------------|-------|
| **CycloneDDS** | Open source C | ~10μs | Production recommandé |
| **FastRTPS** (eProsima) | Open source C++ | ~15μs | Alternative |
| **Connext DDS** | Commercial | ~5μs | Si budget许可证 |

**Configuration QoS pour notre cas d'usage** :

```yaml
# Configuration DDS recommandée pour camion-drones
reliability: reliable          # Garantie de livraison
durability: transient_local    # Données persistantes pour late joiners
history: keep_last(10)         # Buffer de 10 messages
deadline: 100ms               # Deadline pour données critiques
liveliness: automatic         # Auto-monitoring des nœuds
```

### 2.3 Simulateur

| Simulateur | Version | Points forts |
|------------|---------|--------------|
| **Gazebo Sim** | Fortress/Harmonic | Référence industrielle, intégration ROS2 |
| **Webots** | 2024+ | Simplication, modèle 3D riche |
| **AirSim** | - | Principalement drones aériens |

**Gazebo sim recommandé** :
- Intégration native `ros_gz_bridge`
- Physique haute fidélité pour véhicules
- Support multi-robot
- Capteurs simulables (LiDAR, caméra, GPS)

**Plugins utilisés** :
- `gz-sim-physics-system` : dynamique véhicule
- `gz-sim-sensorsystem` : LidAR, caméras
- `gz-sim-scene-broadcaster` : synchronisation temps réel

### 2.4 Backend

```
┌────────────────────────────────────────────────────────────────┐
│                     ARCHITECTURE BACKEND                        │
├────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ┌─────────────┐    ┌─────────────┐    ┌─────────────┐        │
│  │  Kubernetes │    │   Istio     │    │   Ingress   │        │
│  │   (K3s)     │    │   (Service  │    │   (nginx)   │        │
│  │             │    │    Mesh)    │    │             │        │
│  └─────────────┘    └─────────────┘    └─────────────┘        │
│          │                 │                 │                 │
│  ┌───────┴─────────────────┴─────────────────┴────────┐      │
│  │                   PODS                                │      │
│  │  ┌─────────┐  ┌─────────┐  ┌─────────┐  ┌─────────┐ │      │
│  │  │ API GW  │  │ Telemetry│  │  Mission │  │ Analytics│ │      │
│  │  │ (gRPC)  │  │ Handler │  │ Planner  │  │  Worker  │ │      │
│  │  └─────────┘  └─────────┘  └─────────┘  └─────────┘ │      │
│  └──────────────────────────────────────────────────────┘      │
│          │                 │                 │                 │
│  ┌───────┴─────────────────┴─────────────────┴────────┐      │
│  │                   DATA LAYER                        │      │
│  │  ┌─────────┐  ┌─────────┐  ┌─────────┐             │      │
│  │  │ Kafka  │  │PostgreSQL│  │  Redis  │             │      │
│  │  │        │  │          │  │         │             │      │
│  │  └─────────┘  └─────────┘  └─────────┘             │      │
│  └──────────────────────────────────────────────────────┘      │
│                                                                │
└────────────────────────────────────────────────────────────────┘
```

**Technologies Backend** :

| Composant | Technologie | Justification |
|-----------|-------------|---------------|
| **Orchestration** | Kubernetes (K3s) | Léger, conçu pour edge et cloud |
| **Service Mesh** | Istio | mTLS automatique, observabilité |
| **Streaming events** | Apache Kafka | Haute capacité, rétention configurable |
| **Base de données** | PostgreSQL + TimescaleDB | Séries temporelles pour métriques |
| **Cache** | Redis | Faible latence, Pub/Sub intégré |
| **APIs** | gRPC + REST + MQTT | Polyvalence, compatibilité IoT |

### 2.5 Application Mobile

| Framework | Langage | Avantages |
|-----------|---------|-----------|
| **Flutter** | Dart | Performance native, UI cohérente |
| **React Native** | TypeScript | Écosystème riche, équipe existante |

**Recommandation** : Flutter pour :
- Performance comparable au natif
- UI унифицированная (iOS + Android)
- Intégration ROS2 possible via `ros2_client`
- Hot reload pour développement rapide

---

## 3. Communication système

### 3.1 Topologie de communication

```
┌─────────────────────────────────────────────────────────────────────────┐
│                     TOPOLOGIE DE COMMUNICATION                         │
│                                                                          │
│   ┌────────────────────────────────────────────────────────────────┐   │
│   │                    DDS ROS2 DOMAIN                              │   │
│   │                                                                 │   │
│   │   /camera/front            /cmd_vel                            │   │
│   │       │                         │                               │   │
│   │       ▼                         ▼                               │   │
│   │   ┌─────────────────────────────────────┐                     │   │
│   │   │     TOPIC DDS (intra-vehicule)     │                     │   │
│   │   │  /scan, /odom, /tf, /battery_state  │                     │   │
│   │   └─────────────────────────────────────┘                     │   │
│   │              ▲                    ▲                             │   │
│   │              │                    │                             │   │
│   │         ┌────┴────┐          ┌────┴────┐                        │   │
│   │         │ Camion  │◄────────►│ Drones  │                        │   │
│   │         │  ROS2   │  WIFI    │  ROS2   │                        │   │
│   │         └─────────┘          └─────────┘                        │   │
│   └────────────────────────────────────────────────────────────────┘   │
│                                     │                                    │
│                            ┌────────┴────────┐                          │
│                            │  MQTT Bridge     │                          │
│                            │ (rosbridge_suite)│                          │
│                            └────────┬────────┘                          │
│                                     │                                    │
│                                     ▼                                    │
│   ┌────────────────────────────────────────────────────────────────┐   │
│   │                      BACKEND CLOUD                              │   │
│   │                                                                 │   │
│   │   gRPC Stream (télémétrie) ◄─────► MQTT (alertes) ◄─────► REST │   │
│   │                                                                 │   │
│   └────────────────────────────────────────────────────────────────┘   │
│                                                                          │
└─────────────────────────────────────────────────────────────────────────┘
```

### 3.2 Protocoles par type de communication

| Segment | Protocole | Débit | Latence | Usage |
|---------|-----------|-------|---------|-------|
| **Camion ↔ Drones** | DDS (WiFi/LTE) | Variable | <50ms | Commandes, positions |
| **Camion → Backend** | gRPC + MQTT | 1-10 MB/s | <100ms | Télémétrie continue |
| **Drones → Backend** | MQTT | 100 KB/s | <200ms | Statut, battery |
| **Mobile → Backend** | REST / gRPC | Faible | <300ms | Requêtes utilisateur |

### 3.3 Topics DDS essentiels

```python
# Topics ROS2 pour le système camion-drones
TOPICS = {
    # Navigation et contrôle
    '/cmd_vel': 'geometry_msgs/Twist',              # Contrôle vitesse
    '/odom': 'nav_msgs/Odometry',                   # Odométrie
    '/localization/pose': 'geometry_msgs/Pose',    # Position
    
    # Capteurs
    '/scan': 'sensor_msgs/LaserScan',               # LiDAR
    '/camera/front/image_raw': 'sensor_msgs/Image', # Caméra
    '/gps/fix': 'sensor_msgs/NavSatFix',            # GPS
    
    # Mission
    '/mission/waypoints': 'nav_msgs/Path',          # Waypoints
    '/mission/status': 'std_msgs/String',          # Statut mission
    
    # Spécifique drone
    '/drone_#/battery_state': 'sensor_msgs/BatteryState',
    '/drone_#/flight_state': 'std_msgs/String',
    '/drone_#/target_detected': 'std_msgs/Bool',
}
```

### 3.4 Bridge ROS2 ↔ Backend

```python
# rosbridge_suite configuration pour gateway
rosbridge_websocket:
  ros_api: "ws://camion-host:9090/rosapi"
  topics_bridge:
    - ros_topic: "/telemetry/*"
      mqtt_topic: "vehicle/telemetry"
    - ros_topic: "/mission/*"
      mqtt_topic: "vehicle/mission"
    - ros_topic: "/alert/*"
      mqtt_topic: "vehicle/alerts"
  services_bridge:
    - ros_service: "/request_drone_deploy"
      mqtt_topic: "command/drone/deploy"
```

---

## 4. Protocole de synchronisation

### 4.1 Protocole rendez-vous (Rendezvous Protocol)

```
┌─────────────────────────────────────────────────────────────────────────┐
│                    PROTOCOLE RENDEZ-VOUS                                 │
│                                                                          │
│   CAMION                                                              DRONE                                                              
│     │                                                                   │                                             
│     │  1. BROADCAST: RendezvousOffer                                   │                                             
│     │     ┌─────────────────────────────────────┐                      │                                             
│     │     │ {                                   │                      │                                             
│     │     │   type: "rendezvous_offer",         │                      │                                             
│     │     │   timestamp: 1700000000000,         │                      │                                             
│     │     │   truck_position: [x, y, z],        │                      │                                             
│     │     │   truck_velocity: 5.2,               │                      │                                             
│     │     │   target_zone: "loading_zone_A",    │                      │                                             
│     │     │   expires_in_ms: 30000               │                      │                                             
│     │     │ }                                   │                      │                                             
│     │     └─────────────────────────────────────┘                      │                                             
│     │ ─────────────────────────────────────────────────►               │                                             
│     │                                                                   │                                             
│     │                                             2. SELECT BEST OFFER │                                             
│     │                                                (distance + bat.) │                                             
│     │                                                                   │                                             
│     │  3. RendezvousConfirm                                             │                                             
│     │     ┌─────────────────────────────────────┐                      │                                             
│     │     │ {                                   │                      │                                             
│     │     │   type: "rendezvous_confirm",       │                      │                                             
│     │     │   offer_id: "offer_001",            │                      │                                             
│     │     │   drone_id: "drone_03",             │                                             
│     │     │   eta_seconds: 45,                  │                                             
│     │     │   approach_vector: [x, y, z]        │                                             
│     │     │ }                                   │                      │                                             
│     │     └─────────────────────────────────────┘                      │                                             
│     │ ◄─────────────────────────────────────────────────                │                                             
│     │                                                                   │                                             
│     │  4. SYNC: Début de la mission                                    │                                             
│     │     (drones se positionnent, camion ralentit)                     │                                             
│     │                                                                   │                                             
└─────────────────────────────────────────────────────────────────────────┘
```

### 4.2 Algorithme de prédiction (EKF + LSTM)

```python
# Prédiction de position 30-120 secondes à l'avance

import numpy as np
from filterpy.kalman import ExtendedKalmanFilter

class RendezvousPredictor:
    """
    Prédiction hybride: EKF pour fusion capteurs + LSTM pour apprentissage temporel
    """
    
    def __init__(self):
        # Extended Kalman Filter (modèle cinématique)
        self.ekf = ExtendedKalmanFilter(dim_x=6, dim_z=4)
        self.ekf.F = np.array([  # Modèle vitesse constante
            [1, 0, 0, 0.1, 0, 0],   # x += vx*dt
            [0, 1, 0, 0, 0.1, 0],   # y += vy*dt
            [0, 0, 1, 0, 0, 0.1],   # z += vz*dt
            [0, 0, 0, 1, 0, 0],     # vx
            [0, 0, 0, 0, 1, 0],     # vy
            [0, 0, 0, 0, 0, 1],     # vz
        ])
        
        # LSTM pour patterns temporels (vitesse, trafic, etc.)
        self.lstm_model = self.build_lstm_model()
        
    def predict(self, truck_state, dt=30):
        """
        Prédit la position du camion dans dt secondes
        
        Returns:
            predicted_position: [x, y, z, vx, vy, vz]
            confidence: 0-1
        """
        # 1. Prédiction EKF (court terme: <10s)
        ekf_pred = self.ekf.predict()
        
        # 2. Correction LSTM (moyen terme: 10-120s)
        # Entraîné sur historiques de trajectoires
        lstm_features = self.extract_features(truck_state)
        lstm_correction = self.lstm_model.predict(lstm_features)
        
        # 3. Fusion des prédictions
        if dt < 10:
            return ekf_pred, 0.9
        else:
            final_pred = 0.3 * ekf_pred + 0.7 * lstm_correction
            confidence = max(0.5, 1.0 - dt/120)  # Confiance décroit avec dt
            return final_pred, confidence
```

### 4.3 Paramètres de synchronisation

| Paramètre | Valeur | Description |
|-----------|--------|-------------|
| **Rendezvous broadcast interval** | 5s | Fréquence offre camion |
| **Offer validity** | 30s | Temps validité offre |
| **Confirmation timeout** | 10s | Timeout réponse drone |
| **Sync tolerance distance** | 2m | Tolérance position finale |
| **Max prediction horizon** | 120s | Horizon max prédiction |
| **Re-sync trigger** | 10s dérive | Déclencheur re-synchronisation |

---

## 5. Sécurité

### 5.1 Architecture de sécurité

```
┌─────────────────────────────────────────────────────────────────────────┐
│                      ARCHITECTURE SÉCURITÉ                               │
│                                                                          │
│   ┌────────────────────────────────────────────────────────────────┐    │
│   │                    SECURITY LAYER                              │    │
│   │                                                                 │    │
│   │  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐      │    │
│   │  │   TLS    │  │   mTLS   │  │   JWT    │  │   ACL    │      │    │
│   │  │  1.1.1   │  │ Bidirect.│  │  Token   │  │  Policy  │      │    │
│   │  └──────────┘  └──────────┘  └──────────┘  └──────────┘      │    │
│   │        │              │             │             │            │    │
│   │        └──────────────┴─────────────┴─────────────┘            │    │
│   │                                │                                 │    │
│   │  ┌──────────────────────────────┴───────────────────────────┐   │    │
│   │  │                   HSM / IAM                              │   │    │
│   │  │  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐       │   │    │
│   │  │  │  Keycloak  │  │   Vault     │  │  cert-mgr   │       │   │    │
│   │  │  │  (OIDC)    │  │  (Secrets)  │  │ (Certificates)│     │   │    │
│   │  │  └─────────────┘  └─────────────┘  └─────────────┘       │   │    │
│   │  └────────────────────────────────────────────────────────────┘   │    │
│   └────────────────────────────────────────────────────────────────┘    │
│                                                                          │
└─────────────────────────────────────────────────────────────────────────┘
```

### 5.2 Chiffrement E2E (End-to-End)

| Couche | Technologie | Application |
|--------|-------------|-------------|
| **Transport** | TLS 1.3 | Toutes communications réseau |
| **Application** | ChaCha20-Poly1305 | Chiffrement messages sensibles |
| **Stockage** | AES-256-GCM | Chiffrement base de données |

```python
# Exemple de chiffrement applicatif pour données sensibles

from cryptography.hazmat.primitives.ciphers.aead import ChaCha20Poly1305

class SecureMessenger:
    def __init__(self, key: bytes):  # Clé dérivée du HSM
        self.cipher = ChaCha20Poly1305(key)
        
    def encrypt_message(self, plaintext: bytes, aad: bytes) -> bytes:
        """
        Chiffrement avec authentification
        - ChaCha20-Poly1305 (AEAD)
        - Additional Authenticated Data pour contexte
        """
        nonce = os.urandom(12)  # Unique par message
        ciphertext = self.cipher.encrypt(nonce, plaintext, aad)
        return nonce + ciphertext
    
    def decrypt_message(self, ciphertext: bytes, aad: bytes) -> bytes:
        """Déchiffrement et vérification authenticité"""
        nonce = ciphertext[:12]
        ciphertext = ciphertext[12:]
        return self.cipher.decrypt(nonce, ciphertext, aad)
```

### 5.3 mTLS (Mutual TLS)

```yaml
# Configuration Istio mTLS
apiVersion: security.istio.io/v1beta1
kind: PeerAuthentication
metadata:
  name: mtls-strict
spec:
  mtls:
    mode: STRICT
---
apiVersion: security.istio.io/v1beta1
kind: AuthorizationPolicy
metadata:
  name: backend-authz
spec:
  selector:
    matchLabels:
      app: backend
  action: ALLOW
  rules:
  - from:
    - source:
        principals: ["cluster.local/ns/default/sa/camion"]
    - source:
        principals: ["cluster.local/ns/default/sa/drone-*"]
  - to:
    - operation:
        methods: ["POST", "GET"]
        paths: ["/api/v1/*"]
```

### 5.4 Gestion d'identité et accès (IAM)

| Composant | Rôle | Implementation |
|-----------|------|----------------|
| **Keycloak** | Identity Provider | OIDC, OAuth 2.0 |
| **Vault** | Gestion secrets | HashiCorp Vault |
| **cert-manager** | PKI automatique | Kubernetes operator |

```python
# Vérification JWT pour authentification mobile

import jwt
from jwt import PyJWKClient

class JWTValidator:
    def __init__(self, jwks_url: str):
        self.jwks_client = PyJWKClient(jwks_url)
        
    def validate_token(self, token: str) -> dict:
        """
        Valide JWT et retourne claims
        """
        signing_key = self.jwks_client.get_signing_key_from_jwt(token)
        
        claims = jwt.decode(
            token,
            signing_key.key,
            algorithms=["RS256"],
            audience="waste-collection-api",
            issuer="waste-collection-auth"
        )
        
        # Vérifications supplémentaires
        if claims.get('role') not in ['admin', 'operator', 'viewer']:
            raise PermissionError("Rôle insuffisant")
            
        return claims
```

### 5.5 Contrôle d'accès (ACL)

```yaml
# Politique ACL pour ressources
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: drone-controller
rules:
- apiGroups: [""]
  resources: ["pods"]
  resourceNames: ["drone-*"]
  verbs: ["get", "list", "watch", "update"]
- apiGroups: ["coordination.k8s.io"]
  resources: ["leases"]
  verbs: ["get", "create", "update"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: drone-controller-binding
subjects:
- kind: ServiceAccount
  name: drone-controller
  namespace: robotics
roleRef:
  kind: Role
  name: drone-controller
  apiGroup: rbac.authorization.k8s.io
```

---

## 6. Langages et frameworks

### 6.1 Tableau récapitulatif

| Couche | Langage | Framework | Bibliothèque clé |
|--------|---------|-----------|-------------------|
| **Camion - Control** | C++17 | ROS2 Humble | rclcpp, nav2, ros2_control |
| **Camion - Mission** | Python 3.11 | ROS2 | rclpy, actionlib, smach |
| **Drone - Control** | C++17 | ROS2 Humble | rclcpp, mavros |
| **Drone - IA** | Python 3.11 | PyTorch | ultralytics, deepsort |
| **Backend - API** | Go 1.21 | gRPC, Gin | grpc-go, kafka-go |
| **Backend - Worker** | Python 3.11 | FastAPI | asyncio, numpy |
| **Mobile** | Dart | Flutter | grpc-dart, provider |
| **Simulateur** | Python/C++ | Gazebo | gz-sim, ign-physics |

### 6.2 Structure des nœuds ROS2

**Nœud C++ pour contrôle camion** :

```cpp
// truck_control_node.cpp
#include <rclcpp/rclcpp.hpp>
#include <geometry_msgs/msg/twist.hpp>
#include <nav_msgs/msg/odometry.hpp>

class TruckControlNode : public rclcpp::Node {
public:
    TruckControlNode() : Node("truck_control") {
        // Publisher cmd_vel
        cmd_vel_pub_ = this->create_publisher<geometry_msgs::msg::Twist>("/cmd_vel", 10);
        
        // Subscriber odometry
        odom_sub_ = this->create_subscription<nav_msgs::msg::Odometry>(
            "/odom", 10,
            [this](const nav_msgs::msg::Odometry::SharedPtr msg) {
                this->odom_callback(msg);
            }
        );
        
        // Timer contrôle (10Hz)
        control_timer_ = this->create_wall_timer(
            100ms, std::bind(&TruckControlNode::control_loop, this)
        );
    }

private:
    void control_loop() {
        // Logique de contrôle basée sur état
    }
    
    rclcpp::Publisher<geometry_msgs::msg::Twist>::SharedPtr cmd_vel_pub_;
    rclcpp::Subscription<nav_msgs::msg::Odometry>::SharedPtr odom_sub_;
    rclcpp::TimerBase::SharedPtr control_timer_;
};

int main(int argc, char** argv) {
    rclcpp::init(argc, argv);
    rclcpp::spin(std::make_shared<TruckControlNode>());
    rclcpp::shutdown();
    return 0;
}
```

**Nœud Python pour mission** :

```python
# mission_controller.py
import rclpy
from rclpy.node import Node
from nav_msgs.msg import Path
from std_msgs.msg import String

class MissionController(Node):
    def __init__(self):
        super().__init__('mission_controller')
        
        self.waypoints_sub = self.create_subscription(
            Path, 
            '/mission/waypoints', 
            self.waypoints_callback
        )
        
        self.status_pub = self.create_publisher(
            String,
            '/mission/status',
            10
        )
        
    def waypoints_callback(self, msg):
        self.get_logger().info(f'Reçu {len(msg.poses)} waypoints')
        
def main(args=None):
    rclpy.init(args=args)
    node = MissionController()
    rclpy.spin(node)
    node.destroy_node()
    rclpy.shutdown()

if __name__ == '__main__':
    main()
```

### 6.3 Backend Go - API gRPC

```go
// cmd/vehicle-service/main.go
package main

import (
    "context"
    "net"
    "log"
    
    "google.golang.org/grpc"
    "google.golang.org/grpc/credentials"
    "google.golang.org/protobuf/types/known/timestamppb"
    
    pb "waste-collection/api/proto/v1"
    "waste-collection/internal/config"
    "waste-collection/internal/kafka"
)

type vehicleService struct {
    pb.UnimplementedVehicleServiceServer
    kafkaProducer *kafka.Producer
}

func (s *vehicleService) StreamTelemetry(
    stream pb.VehicleService_StreamTelemetryServer,
) error {
    ctx := stream.Context()
    
    for {
        select {
        case <-ctx.Done():
            return ctx.Err()
        case telemetry, ok := <-streamChan:
            if !ok {
                return nil
            }
            // Publish to Kafka
            s.kafkaProducer.Publish("vehicle.telemetry", telemetry)
        }
    }
}

func main() {
    cfg := config.Load()
    
    // TLS configuration
    creds := credentials.NewTLS(&tls.Config{
        ClientAuth: tls.RequireAndVerifyClientCert,
    })
    
    lis, err := net.Listen("tcp", ":50051")
    if err != nil {
        log.Fatal(err)
    }
    
    grpcServer := grpc.NewServer(grpc.Creds(creds))
    pb.RegisterVehicleServiceServer(grpcServer, &vehicleService{})
    
    log.Printf("Server started on %s", lis.Addr().String())
    grpcServer.Serve(lis)
}
```

---

## 7. Contraintes temps réel

### 7.1 Architecture temps réel

```
┌─────────────────────────────────────────────────────────────────────────┐
│                    ARCHITECTURE TEMPS RÉEL                              │
│                                                                          │
│   ┌────────────────────────────────────────────────────────────────┐    │
│   │                    LINUX PREEMPT_RT                            │    │
│   │                                                                 │    │
│   │  ┌─────────────────────────────────────────────────────────┐  │    │
│   │  │              KERNEL SPACE (RT)                          │  │    │
│   │  │                                                          │  │    │
│   │  │  ┌─────────┐  ┌─────────┐  ┌─────────┐  ┌─────────┐    │  │    │
│   │  │  │  ROS2   │  │  DDS    │  │ Driver  │  │  HW    │    │  │    │
│   │  │  │  Core   │  │  Layer  │  │ Drivers │  │ Access │    │  │    │
│   │  │  └─────────┘  └─────────┘  └─────────┘  └─────────┘    │  │    │
│   │  └─────────────────────────────────────────────────────────┘  │    │
│   │                              │                                  │    │
│   │  ┌─────────────────────────────────────────────────────────┐  │    │
│   │  │              USER SPACE (Standard)                       │  │    │
│   │  │                                                          │  │    │
│   │  │  ┌─────────┐  ┌─────────┐  ┌─────────┐  ┌─────────┐    │  │    │
│   │  │  │Mission  │  │  Web    │  │ Logging │  │  ML     │    │  │    │
│   │  │  │Planner  │  │ Server  │  │  Agent  │  │Inference│    │  │    │
│   │  │  └─────────┘  └─────────┘  └─────────┘  └─────────┘    │  │    │
│   │  └─────────────────────────────────────────────────────────┘  │    │
│   └────────────────────────────────────────────────────────────────┘    │
│                                                                          │
└─────────────────────────────────────────────────────────────────────────┘
```

### 7.2 Configuration Linux PREEMPT_RT

```bash
# Configuration kernel temps réel (Docker/Host)
# /etc/default/grub

GRUB_CMDLINE_LINUX_DEFAULT="quiet splash \
    preempt=voluntary \
    processor.max_cstate=1 \
    intel_idle.max_cstate=0 \
    isolcpus=1,2,3 \
    nohz_full=1,2,3 \
    rcu_nocbs=1,2,3"

# Configuration CPU isolée pour ROS2
# Attacher les nœuds temps réel aux CPUs isolées
sudo chrt -f 99 ros2 run package node_name  # FIFO, priorité 99
```

### 7.3 Priorités et latences

| Composant | Priorité (nice/chrt) | Latence max | Période |
|-----------|---------------------|-------------|---------|
| **Contrôle moteur** | FIFO 99 | 1ms | 1ms |
| **Lidar/Depth** | FIFO 90 | 5ms | 10ms |
| **DDS publish** | OTHER | 10ms | 10-50ms |
| **Navigation** | OTHER | 50ms | 100ms |
| **Mission planner** | OTHER | 100ms | 500ms |
| **Backend sync** | IDLE | 1000ms | 1-10s |

```python
# Configuration priorité processus Python

import os
import ctypes
import ctypes.util

# Constants
SCHED_FIFO = 1
SCHED_RR = 2
PRIORITY = 99

libc = ctypes.CDLL(ctypes.util.find_library('c'))

class Scheduler:
    @staticmethod
    def set_realtime(pid=None):
        """Configure un processus en temps réel (doit être root)"""
        pid = pid or os.getpid()
        
        class sched_param(ctypes.Structure):
            _fields_ = [('sched_priority', ctypes.c_int)]
        
        param = sched_param(PRIORITY)
        
        result = libc.sched_setscheduler(
            pid, 
            SCHED_FIFO, 
            ctypes.byref(param)
        )
        
        if result != 0:
            raise RuntimeError(f"Échec configuration RT: {os.strerror(ctypes.get_errno())}")
        
        # Lock mémoire (évite swap)
        libc.mlockall(0x01 | 0x02)  # MCL_CURRENT | MCL_FUTURE
```

### 7.4 QoS ROS2 pour temps réel

```python
# Configuration QoS pour garantis temps réel

from rclpy.qos import QoSProfile, QoSReliabilityPolicy, QoSDurabilityPolicy

# Profile pour contrôle critique (camion-drones)
realtime_qos = QoSProfile(
    reliability=QoSReliabilityPolicy.RELIABLE,  # Garantie livraison
    durability=QoSDurabilityPolicy.TRANSIENT_LOCAL,  # Persistant
    depth=10,  # Queue size
    deadline=rclpy.duration.Duration(seconds=0.1),  # 100ms deadline
    liveliness=rclpy.duration.Duration(seconds=1),  # Check toutes secondes
)

# Profile pour données volumineuses (caméra, LiDAR)
best_effort_qos = QoSProfile(
    reliability=QoSReliabilityPolicy.BEST_EFFORT,
    durability=QoSDurabilityPolicy.VOLATILE,
    depth=1,  # Latest only
)

# Application aux publishers/subscribers
cmd_vel_pub = node.create_publisher(
    Twist,
    '/cmd_vel',
    qos_profile=realtime_qos
)

scan_sub = node.create_subscription(
    LaserScan,
    '/scan',
    callback=scan_callback,
    qos_profile=best_effort_qos
)
```

### 7.5 Latences attendues

| Chemin | Latence typique | Latence max (worst case) |
|--------|----------------|-------------------------|
| Camion → Drone (local WiFi) | 5-20ms | 50ms |
| Camion → Drone (LTE) | 30-80ms | 200ms |
| Capteur → Traitement | <1ms | 5ms |
| Traitement → Commande moteur | <2ms | 10ms |
| Backend ↔ Camion (4G) | 100-300ms | 1s |
| Mobile → Backend | 50-150ms | 500ms |

---

## 8. Logs et télémétrie

### 8.1 Architecture d'observabilité

```
┌─────────────────────────────────────────────────────────────────────────┐
│                  ARCHITECTURE OBSERVABILITÉ                             │
│                                                                          │
│   VÉHICULES                      BACKEND              MONITORING       │
│                                                                          │
│  ┌──────────┐                  ┌─────────────┐        ┌─────────────┐   │
│  │ FluentBit│                  │   Kafka     │        │  Prometheus │   │
│  │ (Agent)  │────────────────►│  (Buffer)   │◄──────│  (Metrics)  │   │
│  └──────────┘                  └─────────────┘        └──────┬──────┘   │
│       │                               │                        │          │
│       │                        ┌──────┴──────┐                 │          │
│       │                        │   Fluentd   │                 │          │
│       │                        │ (Consumer)  │                 │          │
│       │                        └──────┬──────┘                 │          │
│       │                               │                        │          │
│       ▼                               ▼                        ▼          │
│  ┌──────────────────────────────────────────────────────────────────┐    │
│  │                    ELASTICSEARCH + KIBANA                       │    │
│  │                    (Logs centralisés)                          │    │
│  └──────────────────────────────────────────────────────────────────┘    │
│                                                                          │
│  ┌──────────────────────────────────────────────────────────────────┐    │
│  │                    GRAFANA + ALERTMANAGER                        │    │
│  │                    (Dashboards + Alertes)                        │    │
│  └──────────────────────────────────────────────────────────────────┘    │
│                                                                          │
└─────────────────────────────────────────────────────────────────────────┘
```

### 8.2 Métriques collectées

| Catégorie | Métriques | Intervalle |
|-----------|-----------|------------|
| **Véhicule** | Vitesse, consommation, position GPS | 1s |
| **Moteurs** | RPM, température, couple | 10ms |
| **Batterie** | Tension, courant, SOC, santé | 1s |
| **Drones** | Altitude, batterie, signal GPS | 1s |
| **Mission** | Progression, ETA, erreurs | 5s |
| **Réseau** | Latence, paquet perdu, bande passante | 5s |
| **Sécurité** | Auth échecs, anomalies | Event |

```python
# Export Prometheus depuis ROS2

from prometheus_client import Counter, Histogram, Gauge
import rclpy
from rclpy.node import Node

# Métriques
vehicle_speed = Gauge('vehicle_speed_mps', 'Vitesse véhicule', ['vehicle_id'])
battery_soc = Gauge('battery_state_of_charge', 'SOC batterie', ['battery_id'])
mission_progress = Gauge('mission_progress_percent', 'Progression mission')
telemetry_latency = Histogram('telemetry_latency_ms', 'Latence télémétrie')
error_count = Counter('errors_total', 'Erreurs', ['error_type'])

class TelemetryNode(Node):
    def __init__(self):
        super().__init__('telemetry')
        # ...
        
    def publish_metrics(self):
        vehicle_speed.labels(vehicle_id=self.vehicle_id).set(self.current_speed)
        battery_soc.labels(battery_id='main').set(self.battery_soc)
        mission_progress.set(self.progress)
```

### 8.3 Structure des logs

```json
{
  "timestamp": "2026-03-31T22:00:00.000Z",
  "level": "INFO",
  "logger": "truck.mission.planner",
  "message": "Nouvelle mission démarrée",
  "context": {
    "mission_id": "mission_2026_0315",
    "vehicle_id": "truck_01",
    "drone_fleet": ["drone_01", "drone_02"]
  },
  "fields": {
    "waypoints_count": 12,
    "estimated_duration_min": 45,
    "zone_type": "industrial"
  },
  "trace_id": "a1b2c3d4e5f6",
  "span_id": "span_001"
}
```

### 8.4 Pipeline de logs

```yaml
# Configuration Fluentd pour Kubernetes

<match vehicle.**>
  @type kafka
  brokers kafka-cluster:9092
  topic_key logs.vehicle
  partition_key key
  compression_codec gzip
  max_send_retries 3
  required_acks -1
</match>

<match telemetry.**>
  @type kafka
  brokers kafka-cluster:9092
  topic_key telemetry
  partition_key key
  # Buffering pour gros volumes
  buffer_type file
  buffer_path /var/log/fluent/telemetry
  flush_interval 5s
  chunk_limit_size 1m
</match>

<filter **>
  @type prometheus
  metrics_type counter
  <metric>
    name logs_total
    type counter
    desc Nombre total de logs
  </metric>
</filter>
```

### 8.5 Dashboards Grafana recommandés

| Dashboard | Source | Usage |
|-----------|--------|-------|
| **Fleet Overview** | Prometheus | Vue d'ensemble de la flotte |
| **Vehicle Details** | Prometheus + Elasticsearch | Métriques détaillées |
| **Mission Status** | PostgreSQL | Progression missions |
| **Network Health** | Prometheus | Connectivité réseau |
| **Security Events** | Elasticsearch | Audit sécurité |
| **Drone Fleet** | Prometheus | Statut drones |

```yaml
# Alert.example.yaml
groups:
- name: vehicle-alerts
  rules:
  - alert: VehicleOffline
    expr: up{job="vehicle"} == 0
    for: 5m
    labels:
      severity: critical
    annotations:
      summary: "Véhicule {{ $labels.vehicle_id }} hors ligne"
      
  - alert: BatteryLow
    expr: battery_soc < 0.2
    for: 2m
    labels:
      severity: warning
    annotations:
      summary: "Batterie faible: {{ $labels.battery_id }}"
      
  - alert: HighLatency
    expr: histogram_quantile(0.95, telemetry_latency) > 500
    for: 5m
    labels:
      severity: warning
    annotations:
      summary: "Latence élevée détectée"
```

### 8.6 Configuration cache edge

```python
# Edge caching pour intermittent connectivity

import json
import sqlite3
from pathlib import Path

class EdgeCache:
    """
    Cache local avec synchronisation automatique
    """
    def __init__(self, cache_dir: str = "/var/cache/telemetry"):
        self.db = sqlite3.connect(f"{cache_dir}/telemetry.db")
        self._init_schema()
        
    def _init_schema(self):
        self.db.execute("""
            CREATE TABLE IF NOT EXISTS telemetry (
                id INTEGER PRIMARY KEY AUTOINCREMENT,
                timestamp INTEGER NOT NULL,
                vehicle_id TEXT NOT NULL,
                payload TEXT NOT NULL,
                synced INTEGER DEFAULT 0
            )
        """)
        
    def store(self, vehicle_id: str, payload: dict):
        self.db.execute(
            "INSERT INTO telemetry (timestamp, vehicle_id, payload) VALUES (?, ?, ?)",
            (int(time.time()), vehicle_id, json.dumps(payload))
        )
        self.db.commit()
        
    def get_unsynced(self, limit: int = 100):
        cursor = self.db.execute(
            "SELECT * FROM telemetry WHERE synced = 0 LIMIT ?",
            (limit,)
        )
        return cursor.fetchall()
        
    def mark_synced(self, ids: list):
        placeholders = ','.join('?' * len(ids))
        self.db.execute(
            f"UPDATE telemetry SET synced = 1 WHERE id IN ({placeholders})",
            ids
        )
        self.db.commit()
```

---

## 9. Récapitulatif et recommandations

### 9.1 Tableau des choix finals

| Aspect | Choix | Version |
|--------|-------|---------|
| **ROS2** | Humble Hawksbill | 2022 LTS |
| **DDS** | CycloneDDS | 0.10.x |
| **Simulateur** | Gazebo Sim | Fortress |
| **Orchestration** | Kubernetes (K3s) | 1.28+ |
| **Streaming** | Apache Kafka | 3.6+ |
| **Base de données** | PostgreSQL + TimescaleDB | 15+ |
| **Cache** | Redis | 7+ |
| **API** | gRPC + REST + MQTT | - |
| **Mobile** | Flutter | 3.x |
| **Backend API** | Go 1.21 | - |
| **IAM** | Keycloak | 24+ |
| **Monitoring** | Prometheus + Grafana | - |
| **Logs** | ELK Stack | 8.x |

### 9.2 Prochaines étapes

1. **Phase 1** (Sprint 1-4) : Setup infrastructure, ROS2 baseline, simulation
2. **Phase 2** (Sprint 5-8) : Communication DDS, protocole rendez-vous
3. **Phase 3** (Sprint 9-12) : Backend cloud, API, intégrations
4. **Phase 4** (Sprint 13-16) : Application mobile, UI
5. **Phase 5** (Sprint 17-20) : Tests end-to-end, sécurité, optimisation

### 9.3 Risques et mitigations

| Risque | Probabilité | Impact | Mitigation |
|--------|-------------|--------|------------|
| Latence DDS trop élevée | Moyenne | Critique | Benchmark DDS, tuning QoS |
| Connectivité intermittent | Haute | Moyen | Cache edge, replay buffer |
| Sécurité endpoint | Haute | Critique | mTLS, rotation clés |
| Mauvaise synchronisation | Moyenne | Critique | GPS PTP, NTP stratum 1 |
| Performance ML edge | Moyenne | Moyen | Quantisation modèles |

---

*Document généré selon les spécifications du projet de camion-benne autonome et flotte de drones collecteurs.*
*Version: 1.0 | Date: 2026-03-31*