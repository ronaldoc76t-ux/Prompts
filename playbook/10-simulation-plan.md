# Plan de Simulation - Système Camion-Benne Autonome + Drones Collecteurs

## 1. Choix du Simulateur

### Recommandation : **Gazebo Sim (Ignition Fortress ou Harmonic)**

| Critère | Gazebo Sim | Webots | Isaac Sim |
|---------|------------|--------|-----------|
| Support ROS2 natif | ✅ Excellent | ✅ Bon | ✅ Excellent |
| Modèles 3D UAV/UGV | ✅ large communauté | ✅ Moyen | ✅ (NVIDIA) |
| Physique multi-rotors | ✅ Adapté | ✅ Adapté | ✅ (physX) |
| Coût | Libre | Libre | Propriétaire |
| Intégration outdoor | ✅ Excellent | ⚠️ Limité | ✅ Excellent |

### Justification

**Gazebo Sim** est choisi pour :
- **ROS2 intégré natif** : ros_gz_bridge, ignition-transport, SDFormat
- ** Grande bibliothèque** : modèles URDF/SDF pour drones (PX4, ArduPilot) et véhicules
- **Outdoor robuste** : heightmap, illumination dynamique, météo
- **Communauté active** : maintenance continue, documentation abondante
- **Hardware-in-loop** : compatibilité avec Pixhawk, CAN, ESC

**Version recommandée** : Gazebo Harmonic (ou Fortress pour stability)

---

## 2. Modèles 3D Nécessaires

### 2.1 Camion-benne Autonome

| Élément | Description | Format |
|---------|-------------|--------|
| Châassis | Modèle générique benne 6-8m | URDF + meshes STL/DAE |
| Roues | 4-6 roues avec physics | SDF joints |
| Benne | Trémie basculante, capacité 2-4m³ | Link articulé |
| Capteurs | LiDAR, caméra, GNSS, IMU | Plugins Gazebo |
| Capot radar |隐藏式 radar360° | Visual only |

**Plugins requis** :
- `ros_gz_sim` pour synchronisation temps réel
- `gz-sensors` : LiDAR, cameras, GPS, IMU
- `gz-transport` : topics ROS2

### 2.2 Drone Collecteur

| Élément | Description |
|---------|-------------|
| Frame | Quadrirotor 400-600mm |
| Moteurs + ESC | Modèle physique avec thrust curves |
| Batterie | Modèle énergétique (capacity, discharge) |
| Capteurs | GPS, IMU, caméra downwards, LiDAR |
| Bras de préhension | Mechanism servo-controlled |
| Lumière | LED status (battery, link) |

**Modèles de référence** :
- Iris+ (PX4) : `/usr/share/gz-sim/models/iris`
- Custom SDF basé sur rotor_s

### 2.3 Objets et Environnement

| Catégorie | Objets |
|-----------|--------|
| Déchets | Sacs poubelle, bacs roll, conteneurs |
| Infrastructure | Routes, intersections, panneaux |
| Obstacles | Véhicules, piétons (personnes), cônes |
| Terrain | Heightmap, routes asphaltées |

**Environnement** :
- Ville simulée (quartier industriel)
- Routes avec marquages
- Zones de dépôt désignées

---

## 3. Scénarios de Test

### 3.1 Scénarios Nominaux

| ID | Scénario | Objectif |
|----|----------|----------|
| T-01 | Trafic léger | Validation navigation nominale |
| T-02 | Trafic moyen | Comportement multi-agents |
| T-03 | Trafic dense + obstacles | Navigation réactive |

### 3.2 Scénarios Degrés

| ID | Scénario | Condition adverses |
|----|----------|-------------------|
| D-01 | Perte GNSS | GPS denied, localisation estimée |
| D-02 | Météo adverse | Pluie, visibilité réduite |
| D-03 | Nuit / faible luminosité | Éclairage artificiel |
| D-04 | Panne moteur drone | Atterrissage d'urgence |

### 3.3 Scénarios Communication

| ID | Scénario | Mode |
|----|----------|------|
| C-01 | Perte link radio | Timeout > 5s |
| C-02 | Latence réseau | Delay 100-500ms simulé |
| C-03 | Interférence | Noise injection |

---

## 4. Simulation des Rendez-vous Dynamiques

### 4.1 Concept

Le **rendez-vous dynamique** (RDV) est la manœuvre où un drone rejoint le camion en mouvement pour :
- Déposer les déchets collectés
- Reprendre une nouvelle mission
- Recharger (optionnel)

### 4.2 Modélisation

```
┌─────────────────────────────────────────────────────┐
│  Processus RDV Dynamique                            │
├─────────────────────────────────────────────────────┤
│  1. Camion → broadcast position (topic: /truck/pose)│
│  2. Drone → calcul trajectoire intercept            │
│  3. Accord RDV : Truck.speed ≈ Drone.speed          │
│  4. Approche : distance < 3m                         │
│  5. Raccord : bras préhension → benne               │
│  6. Dépôt / Reprise                                 │
│  7. Séparation                                      │
└─────────────────────────────────────────────────────┘
```

### 4.2 Paramètres de Simulation

| Paramètre | Valeur typique | Plage test |
|-----------|----------------|------------|
| Vitesse camion | 10-30 km/h | 5-50 km/h |
| Vitesse drone | 5-15 m/s | 2-20 m/s |
| Altitude RDV | 3-5 m | 2-10 m |
| Distance latérale | 0-2 m | 0-5 m |
| Durée manœuvre | 10-30 s | 5-60 s |

### 4.3 Défauts Injectés

- **Dérive temporelle** : clock skew entre nodes
- **Perte de positionnement** : drone utilise position dead-reckoning
- **Marge d'erreur** : tolérance position < 0.5m

---

## 5. Simulation des Échecs

### 5.1 Types d'Échec

| Catégorie | Échec | Déclencheur | Comportement |
|-----------|-------|-------------|--------------|
| Communication | Perte signal | topicmute, network cutoff | Drone land on last known position |
| Batterie | Seuil critique | battery < 15% | Return to home, abandon RDV |
| Collision | Détection obstacle | LiDAR proximity < 0.3m | Brake + hover / land |
| Timing | Timeout RDV | t_rdv > t_max (60s) | Abort, retry later |
| Mécanique | Échec trémie | Benne jam sensor | Warning + skip |

### 5.2 Scénarios d'Échec Injectés

| ID | Échec | Sévérité | Métrique impactée |
|----|-------|----------|-------------------|
| F-01 | Perte radio 30s | Critique | Taux succès RDV |
| F-02 | Batterie drone 10% | Majeur | Mission aborted |
| F-03 | Collision évitement | Majeur | Temps additionnel |
| F-04 | Trémie bloquée | Mineur | Déchet non-déposé |

### 5.3 Injection de Défauts (Fault Injection)

```python
# Exemple: Fault injection node ROS2
import rclpy
from rclpy.node import Node

class FaultInjector(Node):
    def __init__(self):
        super().__init__('fault_injector')
        self.create_timer(1.0, self.inject_faults)
    
    def inject_faults(self):
        # Simuler perte signal
        if self.fault_mode == 'signal_loss':
            self.publish_nothing()  # Silence
        # Simuler batterie faible
        elif self.fault_mode == 'low_battery':
            self.publish_battery(10)  # 10%
```

---

## 6. Métriques de Performance

### 6.1 Métriques Principales

| Métrique | Description | Seuil succès |
|----------|-------------|--------------|
| **Taux succès RDV** | % RDV réussis / total | ≥ 95% |
| **Marge position RDV** | Erreur position | < 0.5 m |
| **Marge temporelle RDV** | Délai vs estimé | < 5 s |
| **Temps mission moyen** | Durée cycle complet | Référence -10% |
| **Consommation énergie** | Wh/km (drone) | < référence |

### 6.2 Métriques Secondaires

| Métrique | Description |
|----------|-------------|
| Latence communication | End-to-end /truck → /drone |
| Nombre de collisions | Évitements manqués |
| Temps de récupération | Retour à état nominal |
| Disponibilité système | Uptime / mission |

### 6.3 Instrumentation

```yaml
# Fichier de métriques ROS2
metrics:
  - name: rdv_success_rate
    type: gauge
    topic: /metrics/rdv_success
    
  - name: rdv_position_error
    type: histogram
    topic: /metrics/rdv_error
    
  - name: battery_level
    type: gauge
    topic: /drone/battery/status
    
  - name: comm_latency
    type: histogram
    topic: /metrics/latency
```

---

## 7. Intégration ROS2

### 7.1 Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                    ROS2 SIMULATION STACK                    │
├─────────────────────────────────────────────────────────────┤
│  Nodes:                                                     │
│  ├── /truck_controller     (cmd_vel, feedback)              │
│  ├── /drone_navigator      (local planner)                  │
│  ├── /rdv_coordinator      (state machine)                  │
│  ├── /fault_injector       (simulation fault)               │
│  └── /metrics_collector    (logging)                       │
│                                                             │
│  Topics:                                                    │
│  ├── /truck/pose            (tf, odometry)                  │
│  ├── /drone/pose           (tf, odometry)                  │
│  ├── /rdv/command          (GoTo, Approach, Dock)          │
│  ├── /rdv/status           (Ready, InProgress, Success)   │
│  └── /metrics/*            (performance)                    │
└─────────────────────────────────────────────────────────────┘
```

### 7.2 Packages ROS2

| Package | Rôle |
|---------|------|
| `truck_bringup` | Launch truck, sensors, controllers |
| `drone_bringup` | Launch drone, navigator |
| `rdv_coordinator` | State machine, RDV logic |
| `simulation_utils` | Gazebo plugins, fault injection |
| `metrics_logger` | ros2 bag, prometheus exporter |

### 7.3 Fichiers de Launch

```python
# rdv_simulation.launch.py
from launch import LaunchDescription
from launch_ros.actions import Node
from launch.actions import DeclareLaunchArgument

def generate_launch_description():
    return LaunchDescription([
        # Gazebo
        IncludeLaunchDescription(
            GazeboSimulationLaunch(),
            launch_arguments={'gz_args': '-r empty.sdf'}.items()
        ),
        
        # Truck
        Node(
            package='truck_bringup',
            executable='truck_node',
            output='screen'
        ),
        
        # Drone
        Node(
            package='drone_bringup',
            executable='drone_node',
            output='screen'
        ),
        
        # RDV Coordinator
        Node(
            package='rdv_coordinator',
            executable='rdv_node',
            output='screen',
            parameters=[{'use_fault_injection': True}]
        ),
        
        # Metrics
        Node(
            package='metrics_logger',
            executable='metrics_node',
            output='screen'
        )
    ])
```

### 7.4 Tests CI/CD

```yaml
# .github/workflows/simulation.yml
name: Simulation Tests

jobs:
  simulation-test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      
      - name: Run simulation test
        run: |
          ros2 launch rdv_bringup rdv_simulation.launch.py \
            test_scenario:=T-01 \
            fault_injection:=false
          
      - name: Collect metrics
        run: python3 scripts/analyze_metrics.py
        
      - name: Publish results
        run: |
          echo "## Results" >> $GITHUB_STEP_SUMMARY
          cat results/metrics.json >> $GITHUB_STEP_SUMMARY
```

### 7.5 Ros2 Bag

```bash
# Enregistrement d'une simulation
ros2 bag record -a -o /data/simulation_t01

# Replay pour analyse
ros2 bag play /data/simulation_t01 --rate 0.5
```

---

## 8. Plan de Validation

| Phase | Description | Durée |
|-------|-------------|-------|
| Phase 1 | Simulation unitaire (truck seul, drone seul) | 1 semaine |
| Phase 2 | RDV nominal (T-01) | 1 semaine |
| Phase 3 | Scénarios dégradés (D-01, C-01) | 1 semaine |
| Phase 4 | Échecs et récupération (F-01 à F-04) | 1 semaine |
| Phase 5 | Trafic dense (T-03) + intégration | 1 semaine |

---

## 9. Références

- [Gazebo Sim Documentation](https://gazebosim.org/docs)
- [ROS2 Navigation](https://navigation.ros.org/)
- [PX4 Simulation](https://docs.px4.io/main/en/simulation/)
- Ignition Transport :Topics et services
- SDFormat : Modèles robotiques

---

*Document généré pour validation système camion-benne autonome + flotte drones*