# Coordination Multi-Agents

## Architecture de coordination pour système camion-drones avec backend cloud

---

## 1. Vue d'Ensemble

### 1.1 Objectif
Fournir une architecture permettant la coordination temps réel entre un camion en mouvement continu, plusieurs drones collecteurs, et un backend cloud d'orchestration.

### 1.2 Composants du système

```
┌─────────────────────────────────────────────────────────────────────┐
│                         BACKEND CLOUD                                │
│                    (AgentOrchestrateur)                              │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐              │
│  │  Prédiction  │  │  Allocation  │  │   Gestion    │              │
│  │   Position   │  │   Mission    │  │    Conflits  │              │
│  └──────────────┘  └──────────────┘  └──────────────┘              │
└─────────────────────────────────────────────────────────────────────┘
           │                    │                    │
           ▼                    ▼                    ▼
    ┌──────────────┐    ┌──────────────┐    ┌──────────────┐
    │   ROS2      │    │   REST/gRPC  │    │   ROS2      │
    │   Topics    │    │   Backup     │    │   Topics    │
    └──────────────┘    └──────────────┘    └──────────────┘
           │                                        │
           ▼                                        ▼
┌─────────────────────┐              ┌─────────────────────┐
│    AgentCamion      │◄────────────►│    AgentDrone(s)    │
│  - Position temps   │   ROS2/DDS   │  - État mission     │
│  - Vitesse heading  │              │  - Capacité restante│
│  - Trajectoire      │              │  - Position actuelle│
└─────────────────────┘              └─────────────────────┘
```

### 1.3 Architecture des agents

| Agent | Responsabilité | Localisation |
|-------|---------------|--------------|
| **AgentCamion** | Émission position, suivi trajectoire | Edge (camion) |
| **AgentDrone** | Exécution mission, rapports état | Edge (drone) |
| **AgentOrchestrateur** | Allocation, prédiction, coordination | Cloud |

---

## 2. Prédiction de Position du Camion

### 2.1 Modèle hybride EKF + LSTM

Le camion ne s'arrête jamais. Pour prédire sa position future, nous combinons :

- **Extended Kalman Filter (EKF)** : modèle physique véhicule
- **LSTM** : apprentissage des patterns de mouvement

#### 2.1.1 Modèle d'état EKF

```
État: x = [position_x, position_y, vitesse, heading, accélération]
```

**Prédiction:**
```
x̂ₖ₊₁ = f(x̂ₖ, uₖ) + wₖ
```

Où `f` intègre le modèle cinématique :
- `position += vitesse * cos(heading) * Δt`
- `position_y += vitesse * sin(heading) * Δt`
- `vitesse += accélération * Δt`
- `heading += taux_rotation * Δt`

**Mise à jour:**
```
ẑₖ = h(x̂ₖ) + vₖ
Kₖ = Pₖ₋₁ Hᵀ (H Pₖ₋₁ Hᵀ + R)⁻¹
x̂ₖ = x̂ₖ₋₁ + Kₖ (zₖ - h(x̂ₖ₋₁))
Pₖ = (I - Kₖ H) Pₖ₋₁
```

#### 2.1.2 LSTM pour résiduel

L'EKF modélise le mouvement nominal. Le LSTM prédit le résidu (écart entre modèle et réalité):

- **Entrée**: séquence des 10 dernières positions + vitesses + headings
- **Sortie**: résidu prédit pour les 5 prochaines secondes
- **Horizon**: 5-30 secondes (configurable)

#### 2.1.3 Prédiction combinée

```
position_prédite(t + τ) = position_EKF(t + τ) + résidu_LSTM(t, τ)
```

### 2.2 Interface de prédiction

```python
class PositionPredictor:
    def predict(self, horizon_seconds: float) -> List[PredictedPosition]:
        """Retourne liste positions prédites pour l'horizon donné"""
        
    def get_confidence_interval(self, timestamp: datetime) -> Tuple[float, float]:
        """Retourne intervalle confiance (marge ± en mètres)"""
```

### 2.3 Paramètres de performance

| Métrique | Cible |
|----------|-------|
| Erreur position 5s | < 0.5 m |
| Erreur position 30s | < 2 m |
| Latence prédiction | < 50 ms |
| Fréquence mise à jour | 10 Hz |

---

## 3. Assignation des Missions Drones

### 3.1 Algorithme hybride : Auction-based + MPC

#### 3.1.1 Phase 1 : Auction (rapide, distribué)

Chaque drone soumissionne pour les missions disponibles :

```
Pour chaque mission m:
    Pour chaque drone d:
        coût_d(m) = distance(d, m) + énergie_estimation(m) + congestion_estimation
    Mission → drone avec coût minimal (si seuil dépassé → deuxième plus bas)
```

**Critères de coût:**
- `distance`: temps de vol jusqu'au point de rendez-vous
- `énergie`: capacité batterie restante vs énergie requise
- `congestion`: risque de conflit avec autres drones

#### 3.1.2 Phase 2 : MPC (optimal, global)

L'orchestrateur optimise globalement avec Model Predictive Control :

```
Minimiser: Σᵢ Σₖ (||xᵢ(k) - x_targetᵢ(k)||² + uᵢ(k)ᵀ R uᵢ(k))

Sujet à:
    - Contraintes dynamiques drones
    - Fenêtres rendez-vous
    - Éviter collisions inter-drones
    - Contraintes énergétiques
```

#### 3.1.3 Résolution de conflits

**Niveau 1 - Local (drones):**
- Ajustement vitesse local
- Attente en vol stationnaire temporaire

**Niveau 2 - Orchestrateur:**
- Réallocation mission
- Modification fenêtre rendez-vous

**Niveau 3 - Opérateur (escalade):**
- Alerte OP pour intervention manuelle
- Si > 3 rejets consécutifs sur même mission

### 3.2 Structure de mission

```python
@dataclass
class Mission:
    id: str
    point_rendezvous: PointLatLon
    fenêtre_début: datetime
    fenêtre_fin: datetime
    priorité: int  # 1-5
    cargaison: CargoSpec
    contraintes: List[Contrainte]
    
@dataclass
class Offre:
    drone_id: str
    mission_id: str
    temps_trajet: float
    énergierequise: float
    confiance: float  # 0-1
```

---

## 4. Fenêtres de Rendez-Vous

### 4.1 Spécifications

| Paramètre | Valeur |
|-----------|--------|
| Granularité temporelle | 1 seconde |
| Tolérance temporelle | ±3 secondes |
| Tolérance spatiale | ±2 mètres |
| Fenêtre minimale | 10 secondes |
| Fenêtre maximale | 120 secondes |

### 4.2 Calcul de fenêtre

```
fenêtre_rv = [
    timestamp_optimal - tolerate_before,
    timestamp_optimal + tolerate_after
]

position_rv = position_camion_prédite(timestamp_optimal)
marge_position = ±2m autour de position_rv
```

### 4.3 Protocole de négociation

```
1. Orchestrateur → Drone: OFFRE_MISSION(point_rv, fenêtre)
2. Drone → Orchestrateur: CONFIRMATION | REJET(reason)
3. Si REJET:
   - Orchestrateur: recalculer fenêtre
   - Ou réallouer à autre drone
4. Si CONFIRMATION:
   - Slot réservé pour 60s
   - Drone confirme approach
```

### 4.4 Gestion des slots

```python
class SlotManager:
    def Réserver(self, drone_id: str, fenêtre: TimeWindow) -> SlotId:
        """Réserver slot si disponible"""
        
    def Libérer(self, slot_id: str) -> None:
        """Libérer slot non utilisé"""
        
    def Confirmer(self, slot_id: str) -> None:
        """Confirmer utilisation imminente"""
        
    def DétecterConflit(self, fenêtre: TimeWindow) -> List[DroneId]:
        """Retourne drones avec fenêtres chevauchantes"""
```

---

## 5. Protocole de Communication

### 5.1 Communication principale : ROS2

#### 5.1.1 Topics ROS2

| Topic | Type | Fréquence | Description |
|-------|------|-----------|-------------|
| `/camion/position` | geometry_msgs/PoseStamped | 10 Hz | Position actuelle camion |
| `/camion/trajectoire` | nav_msgs/Path | 1 Hz | Trajectoire planifiée |
| `/camion/vitesse` | geometry_msgs/Twist | 10 Hz | Vitesse linéaire/angulaire |
| `/drone/{id}/état` | drone_msgs/DroneState | 5 Hz | État drone (idle, en_mission, retour) |
| `/drone/{id}/position` | geometry_msgs/PoseStamped | 10 Hz | Position drone |
| `/orchestrateur/mission` | drone_msgs/Mission | Event | Nouvelle mission assignée |
| `/rendezvous/offre` | drone_msgs/RendezvousOffer | Event | Offre窗口 |
| `/rendezvous/plan` | drone_msgs/RendezvousPlan | Event | Plan confirmé |

#### 5.1.2 Services ROS2

| Service | Type | Description |
|---------|------|-------------|
| `/drone/{id}/accepter_mission` | drone_msgs/AcceptMission | Accepter/rejeter mission |
| `/drone/{id}/annuler_mission` | drone_msgs/CancelMission | Annuler mission en cours |
| `/orchestrateur/get_predictions` | drone_msgs/GetPredictions | Obtenir prédictions camion |

### 5.2 Communication backup : REST/gRPC

En cas d'indisponibilité ROS2/DDS :

#### 5.2.1 REST API

```
Base URL: https://backend.example.com/api/v1

GET  /camion/position          → PositionActuelle
GET  /camion/predictions?h=30s → List<Position>
GET  /drones                   → List<Drone>
POST /missions                 → MissionCreated
GET  /missions/{id}/status    → MissionStatus
POST /rendezvous/confirm      → RendezvousConfirmed
```

#### 5.2.2 gRPC (pour faible latence)

```protobuf
service DroneCoordination {
    rpc GetCamionPosition(CamionRequest) returns (CamionPosition);
    rpc SubmitBid(BidRequest) returns (BidResponse);
    rpc ConfirmRendezvous(ConfirmRequest) returns (ConfirmResponse);
    rpc StreamDroneState(StreamRequest) returns (stream DroneState);
}
```

### 5.3 Protocole de heartbeat

```
Tous les agents envoient heartbeat toutes les 5 secondes:
    - État courant
    - Charge utile (batterie, missions actives)
    
Si > 3 heartbeats perdus → drone considéré hors ligne
→ Réallocation de ses missions
```

---

## 6. Gestion des Échecs et Récupération

### 6.1 Détection d'échecs

| Type Échec | Détection | Délai Détection |
|------------|-----------|-----------------|
| Perte communication | Heartbeat timeout | 15 s |
| Drone hors trajectoire | GPS + prédiction | 10 s |
| Batterie faible | Capteur < 20% | Instant |
| Collision imminente | Perception | < 1 s |
| Mission impossible | Timeout confirmation | 30 s |

### 6.2 Stratégies de récupération

#### 6.2.1 Replanification

```
1. Détecter échec
2. Identifier impact (mission affected, deadline, other drones)
3. Générer nouvelles solutions candidates
4. Évaluer avec critère coût
5. Sélectionner meilleure alternative
6. Communicquer nouveau plan à tous agents concernés
```

#### 6.2.2 Reroutage

Pour drone en route vers rendez-vous :

```
Si chemin bloqué:
    1. Recalculer chemin alternatif (A* ou RRT*)
    2. Évaluer nouvelle ETA
    3. Si ETA > fenêtre + tolérance:
        → Signaler besoin extension fenêtre
    4. Informer orchestrateur du retard
```

#### 6.2.3 Libération de slot

```
Si drone ne peut respecter fenêtre:
    1. Libérer slot réservé (notify SlotManager)
    2. Déclencher nouvelle allocation
    3. Si autre drone disponible → reassigner
    4. Sinon → signaler impossibilité à OP
```

### 6.3 Escalade Opérateur

**Déclencheurs d'escalade:**

| Condition | Action |
|-----------|--------|
| > 3 rejets consécutifs même mission | Alerte OP |
| > 50% fleet inactive | Alerte OP |
| Perte contact > 60s | Alerte OP |
| Collision évitement activé | Log + avertissement |

**Protocole escalade:**

```
1. Orchestrateur génère rapport d'incident
2. Envoi notification PUSH vers interface OP
3. OP dispose de 2 options:
   - Approuver solution alternative proposée
   - Intervenir manuellement
4. Timeout 120s → action automatique (best effort)
```

### 6.4 Machine à états de récupération

```
┌─────────────┐
│   IDLE      │◄──────────────────────────────┐
└──────┬──────┘                               │
       │ INIT                                 │
       ▼                                      │
┌─────────────┐    ┌─────────────┐    ┌───────┴───────┐
│  EN_MISSION │───►│  EN_ROUTE   │───►│ APPROCHE_RV   │
└─────────────┘    └─────────────┘    └───────┬───────┘
       ▲                   │                   │
       │                   ▼                   ▼
       │            ┌─────────────┐    ┌─────────────┐
       └────────────│  ÉCHEC      │───►│   RETOUR    │
                    └─────────────┘    └─────────────┘
                           │
                           ▼
                    ┌─────────────┐
                    │  REPLAN     │─────► IDLE (si résolu)
                    └─────────────┘
                           │
                           ▼
                    ┌─────────────┐
                    │   ESCALADE  │─────► OP
                    └─────────────┘
```

---

## 7. Considérations d'Implémentation

### 7.1 Dépendances

```
ROS2 Foxy/Jazzy
- rclpy, rclcpp
- nav2_msgs
- geometry_msgs

Python 3.10+
- numpy, scipy (EKF)
- tensorflow ou pytorch (LSTM)
- fastapi (REST)
- grpcio (gRPC)

C++
- Eigen (algèbre linéaire)
- Boost (utilitaires)
```

### 7.2 Métriques de performance

| Métrique | Cible |
|----------|-------|
| Latence bout-en-bout assignation | < 500 ms |
| Précision prédiction 10s | < 1 m |
| Taux collision évitée | > 99.9% |
| Disponibilité système | > 99.5% |
| Temps récupération moyen | < 30 s |

### 7.3 Sécurité

- Authentification mTLS pour toutes communications
- Chiffrement end-to-end pour données sensibles
- Rate limiting sur APIs
- Logging d'audit pour escalades OP

---

## 8. Résumé des Interfaces

### 8.1 AgentCamion

```python
class AgentCamion:
    def get_position() -> Pose
    def get_trajectoire() -> Trajectory
    def get_vitesse() -> Twist
    def PublierState()  # ROS2 publisher
```

### 8.2 AgentDrone

```python
class AgentDrone:
    def get_state() -> DroneState
    def accepter_mission(mission: Mission) -> bool
    def suivre_chemin(chemin: Path)
    def retourner_base()
    def SignalerProblème(error: Error)
```

### 8.3 AgentOrchestrateur

```python
class AgentOrchestrateur:
    def prédire_position(horizon: float) -> List[Position]
    def allouer_missions(drones: List[Drone], missions: List[Mission]) -> Allocation
    def gérer_conflits() -> Plan
    def gérer_échec(drone_id: str, failure: Failure) -> RecoveryPlan
    def escalader_si_besoin(incident: Incident)
```

---

*Document généré pour système de coordination multi-agents camion-drones*
*Version 1.0 - Architecture complète*