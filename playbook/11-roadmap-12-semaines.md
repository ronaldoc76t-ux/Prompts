# Roadmap 12 semaines — Projet Camion-Benne Autonome & Drones Collecteurs

> **Projet** : Système autonome de collecte déchets urbain  
> **Composants** : Camion-benne autonome + Flotte drones + Backend cloud + App mobile  
> **Horizon** : 12 semaines (3 mois)  
> **Version** : 1.0  
> **Date** : 31 mars 2026

---

## 📊 Tableau de Bord Synthétique

| Semaine | Phase | Jalon | Livrable Principal | Statut |
|---------|-------|-------|-------------------|--------|
| S1-S2 | 1. Architecture & Spécifications | M1 ✅ | Architecture validée, SPEC.md | ⬜ |
| S3-S4 | 2. PoC Camion ROS2 | M2a | Prototype camion + prédicteur trajectoire | ⬜ |
| S5-S6 | 3. PoC Drone ROS2 | M2b | Prototype drone + contrôle docking | ⬜ |
| S7 | 4. Backend Minimal | M3a | API REST/GraphQL + DB + Auth | ⬜ |
| S8 | 5. Orchestrateur | M3b | Orchestrateur + tests intégrés | ⬜ |
| S9 | 6. Simulation & Optimisation | — | Simulation complète, optimisations | ⬜ |
| S10 | 7. Application Mobile MVP | M4a | App mobile MVP (iOS/Android) | ⬜ |
| S11 | 8. Tests Fiabilité & Sécurité | — | Rapport tests, correctifs sécurité | ⬜ |
| S12 | 9. Déploiement Pré-prod | M4 ✅ | Déploiement, docs, validation | ⬜ |

---

## Phase 1 : Architecture & Spécifications (S1-S2)

### Objectifs
- Définir l'architecture système complète
- Rédiger les spécifications fonctionnelles et techniques
- Valider les choix technologiques

### Livrables

| Livrable | Description | Critère d'acceptation |
|----------|-------------|----------------------|
| `SPEC.md` | Spécifications fonctionnelles complètes | Toutes les fonctionnalités documentées |
| `ARCH.md` | Architecture technique (diagrammes C4) | Schémas validés par l'équipe |
| `TechStack.md` | Choix technologiques justifiés | Décisions validées |
| `RiskRegister.md` | Registre des risques initial | Risques identifiés et cotés |
| `SprintPlan.md` | Planification sprints 1-12 | Backlog priorisé |

### Dépendances
- **Entrée** : Exigences métier收集ées en amont
- **Sortie** → Phase 2 : Architecture validée (M1)

### Ressources

| Rôle | Effectif | Tempsalloué |
|------|----------|-------------|
| Chef de projet technique | 1 | 100% |
| Architecte système | 1 | 100% |
| Ingénieur robotique | 2 | 50% |
| Développeur backend | 1 | 25% |
| Designer UX (specs) | 1 | 25% |

### Outils
- **Modélisation** : Draw.io / Miro / Lucidchart
- **Specs** : Confluence / Notion
- **Gestion projet** : Jira / Linear

---

## Phase 2 : PoC Camion ROS2 (S3-S4)

### Objectifs
- Développer le nœud ROS2 du camion-benne
- Implémenter le prédicteur de trajectoire
- Valider la navigation autonome en environnement contrôlé

### Livrables

| Livrable | Description | Critère d'acceptation |
|----------|-------------|----------------------|
| `truck_navigation` | Nœud ROS2 navigation autonome | Navigation 500m sans intervention |
| `trajectory_predictor` | Prédicteur trajectoire obstacles | Précision ≥ 85% |
| `sensor_fusion` | Fusion données LiDAR/Caméra/Radar | Fusion temps réel < 50ms |
| `poc_truck_demo` | Vidéo démo PoC | Démonstration fonctionnelle |

### Dépendances
- **Entrée** : Architecture validée (M1)
- **Entrée** : Capteurs disponibles (procurement S2)
- **Sortie** → Phase 5 : Intégration orchestrateur

### Ressources

| Rôle | Effectif | Tempsalloué |
|------|----------|-------------|
| Ingénieur robotique ROS2 | 2 | 100% |
| Développeur perception | 1 | 100% |
| Technician hardware | 1 | 50% |

### Outils
- **ROS2** : Humble / Jazzy
- **Simulation** : Gazebo / Isaac Sim
- **CI** : GitHub Actions / GitLab CI

### Risques

| Risque | Probabilité | Impact | Mitigation |
|--------|-------------|--------|------------|
| Délai procurement capteurs | Moyenne | Élevé | Commander dès S1,备用方案 (sim only) |
| Performance prédicteur insuffisante | Moyenne | Moyen | Itérer sur modèle, données synthétiques |
| Problèmes ROS2 réseau | Faible | Élevé | Tests multiréseaux dès S3 |

---

## Phase 3 : PoC Drone ROS2 (S5-S6)

### Objectifs
- Développer le nœud ROS2 des drones collecteurs
- Implémenter le contrôle docking autonome
- Valider la communication drone-camion

### Livrables

| Livrable | Description | Critère d'acceptation |
|----------|-------------|----------------------|
| `drone_navigation` | Nœud ROS2 navigation drone | Vol autonome 100m |
| `docking_controller` | Contrôle docking autonome | Succès ≥ 90% |
| `drone_truck_comm` | Communication drone-camion | Latence < 100ms |
| `fleet_manager` | Gestion flotte 3+ drones | Orchestration OK |
| `poc_drone_demo` | Vidéo démo PoC | Démonstration fonctionnelle |

### Dépendances
- **Entrée** : Phase 2 fonctionnelle
- **Entrée** : Drones disponibles (procurement S4)
- **Sortie** → Phase 5 : Intégration orchestrateur

### Ressources

| Rôle | Effectif | Tempsalloué |
|------|----------|-------------|
| Ingénieur robotique drone | 2 | 100% |
| Développeur embeddé | 1 | 100% |
| Technician hardware | 1 | 50% |

### Outils
- **ROS2** : Humble / Jazzy
- **PX4** : Firmware vol
- **Mavlink** : Protocole communication

### Risques

| Risque | Probabilité | Impact | Mitigation |
|--------|-------------|--------|------------|
| Réglementation drone urbaine | Moyenne | Élevé | Veille réglementaire, certifications early |
| Interférences radio | Moyenne | Moyen | Redondance communication,频率planning |
| Précision GPS en ville | Élevée | Moyen | Fusion GNSS/视觉, RTK si dispo |

---

## Phase 4 : Backend Minimal (S7)

### Objectifs
- Développer l'API backend
- Mettre en place la base de données
- Implémenter l'authentification
- Créer les premiers webhooks

### Livrables

| Livrable | Description | Critère d'acceptation |
|----------|-------------|----------------------|
| `REST_API` | API RESTful endpoints | CRUD complet, OpenAPI 3.0 |
| `GraphQL_API` | (optionnel) API GraphQL | Requêtes complexes ok |
| `Database` | Schéma DB + migrations | PostgreSQL, migrations versionnées |
| `Auth_System` | JWT + OAuth2 | Login, roles, tokens |
| `Webhooks` | Webhooks événements | Camion status, drone alerts |
| `api_docs` | Documentation API | Swagger/OpenAPI docs |

### Dépendances
- **Entrée** : Spécifications backend (M1)
- **Sortie** → Phase 5 : Orchestrateur consomem API

### Ressources

| Rôle | Effectif | Tempsalloué |
|------|----------|-------------|
| Développeur backend | 2 | 100% |
| DevOps | 1 | 50% |
| QA API | 1 | 25% |

### Outils
- **Langage** : Python/FastAPI ou Node.js/Express
- **DB** : PostgreSQL (production), SQLite (dev)
- **Cache** : Redis
- **Docker** : Conteneurisation

### Budget Backend

| Poste | Coût estimatif (3 mois) |
|-------|------------------------|
| Serveurs cloud (dev + staging) | 3 000 € |
| PostgreSQL managed (AWS RDS) | 900 € |
| Redis managed | 300 € |
| Domaines + SSL | 100 € |
| **Total** | **~4 300 €** |

---

## Phase 5 : Orchestrateur & Tests Intégrés (S8)

### Objectifs
- Développer l'orchestrateur central
- Intégrer tous les composants
- Effectuer les premiers tests end-to-end

### Livrables

| Livrable | Description | Critère d'acceptation |
|----------|-------------|----------------------|
| `orchestrator` | Orchestrateur central |调度trucks + drones, gestion faults |
| `integration_tests` | Tests d'intégration | CI pipeline intégration |
| `monitoring` | Dashboard monitoring | Grafana + Prometheus |
| `alerts_system` | Système d'alertes | Notifications seuils |

### Dépendances
- **Entrée** : Phase 2 + 3 + 4 terminées
- **Sortie** → Phase 6 : Simulation complète

### Ressources

| Rôle | Effectif | Tempsalloué |
|------|----------|-------------|
| Architecte système | 1 | 100% |
| Développeur backend | 1 | 100% |
| Ingénieur robotique | 1 | 50% |
| DevOps | 1 | 100% |

### Risques

| Risque | Probabilité | Impact | Mitigation |
|--------|-------------|--------|------------|
| Latence communication inter-composants | Moyenne | Élevé | Tests charge, optimisation réseau |
| Race conditions | Moyenne | Élevé | Design event-driven, tests intensifs |

---

## Phase 6 : Simulation Complète & Optimisation (S9)

### Objectifs
- Exécuter simulation complète système
- Optimiser performances
- Valider scénarios dégradés

### Livrables

| Livrable | Description | Critère d'acceptation |
|----------|-------------|----------------------|
| `full_simulation` | Simulation scénario complet | 1 journée simulée OK |
| `perf_report` | Rapport performances | Latences, throughput documentés |
| `optimizations` | Optimisations appliquées | Améliorations mesurées |
| `fault_scenarios` | Tests modes dégradés | Recovery automatique vérifié |

### Dépendances
- **Entrée** : Phase 5 fonctionnelle
- **Sortie** → Phase 7 : Application mobile

### Ressources

| Rôle | Effectif | Tempsalloué |
|------|----------|-------------|
| Ingénieur QA simulation | 2 | 100% |
| Ingénieur robotique | 1 | 50% |
| Développeur backend | 1 | 25% |

### Outils
- **Simulation** : CARLA / SVL / Gazebo
- **Benchmark** : k6 / Locust

---

## Phase 7 : Application Mobile MVP (S10)

### Objectifs
- Développer application mobile (iOS + Android)
- Implémenter fonctionnalités core
- Intégrer avec API backend

### Livrables

| Livrable | Description | Critère d'acceptation |
|----------|-------------|----------------------|
| `mobile_app` | Application mobile native | APK/IPA fonctionnel |
| `maps_integration` | Cartographie temps réel | Affichage trucks/drones |
| `notifications` | Push notifications | Alerts en temps réel |
| `user_dashboard` | Dashboard utilisateur | Stats, historique |
| `app_store_assets` | Métadonnées stores | Screenshots, descriptions |

### Dépendances
- **Entrée** : API backend stable (S8)
- **Entrée** : Design UX validé (M1)
- **Sortie** → Phase 8 : Tests finals

### Ressources

| Rôle | Effectif | Tempsalloué |
|------|----------|-------------|
| Développeur mobile (iOS) | 1 | 100% |
| Développeur mobile (Android) | 1 | 100% |
| Designer UX mobile | 1 | 50% |
| QA mobile | 1 | 50% |

### Outils
- **Framework** : React Native / Flutter / SwiftUI + Jetpack Compose
- **Maps** : Mapbox / Google Maps
- **Backend client** : REST + WebSocket

### Budget Mobile

| Poste | Coût estimatif (3 mois) |
|-------|------------------------|
| Licences Apple Developer | 99 € |
| Licences Google Play | 25 € |
| Cartographie (Mapbox) | 200 € |
| Push notifications (FCM/APNs) | 50 € |
| **Total** | **~374 €** |

---

## Phase 8 : Tests Fiabilité, Sécurité, Performance (S11)

### Objectifs
- Tests de charge et stress
- Audit sécurité
- Tests fiabilité (MTBF)
- Correctifs

### Livrables

| Livrable | Description | Critère d'acceptation |
|----------|-------------|----------------------|
| `load_tests` | Tests charge | 1000 req/s supporté |
| `security_audit` | Audit sécurité | Vulnérabilités critiques = 0 |
| `reliability_report` | Rapport fiabilité | MTTR, MTBF documentés |
| `penetration_test` | Tests pénétration | OWASP Top 10 vérifié |
| `correctifs` | Correctifs appliqués | Tous les bloquants corrigés |

### Dépendances
- **Entrée** : Phase 6 + 7 fonctionnelles
- **Sortie** → Phase 9 : Déploiement

### Ressources

| Rôle | Effectif | Tempsalloué |
|------|----------|-------------|
| QA Engineer | 2 | 100% |
| Security Engineer | 1 | 50% |
| Développeur full-stack | 1 | 50% |

### Risques

| Risque | Probabilité | Impact | Mitigation |
|--------|-------------|--------|------------|
| Vulnérabilités sécurité critiques | Faible | Critique | Audit externe early si budget |
| Performance insuffisante | Moyenne | Élevé | Buffer S11 pour optimisations |

---

## Phase 9 : Déploiement Pré-prod & Documentation (S12)

### Objectifs
- Déploiement pré-production
- Documentation complète
- Formation équipes
- Validation finale client

### Livrables

| Livrable | Description | Critère d'acceptation |
|----------|-------------|----------------------|
| `preprod_deployment` | Déploiement pré-prod | Stack déployé, vérifié |
| `runbook` | Documentation exploitation | Procedures run/backup/monitoring |
| `api_docs_final` | Documentation API finale | Docs versionnées |
| `user_manual` | Manuel utilisateur | Guide complet |
| `training` | Formation équipes | Sessions réalisées |
| `signoff` | Validation client | Sign-off obtenu |

### Dépendances
- **Entrée** : Phase 8 validée
- **Sortie** → Mise en production

### Ressources

| Rôle | Effectif | Tempsalloué |
|------|----------|-------------|
| DevOps | 2 | 100% |
| Chef de projet | 1 | 50% |
| Technical Writer | 1 | 100% |

### Budget Total Estimatif

| Poste | Coût estimatif (3 mois) |
|-------|------------------------|
| Salaires équipe (8-10 personnes) | ~150 000 € |
| Hardware (capteurs, drones, truck) | ~50 000 € |
| Cloud (dev + staging + preprod) | ~5 000 € |
| Licences logicielles | ~1 000 € |
| Tests externes / audit | ~5 000 € |
| **Total** | **~211 000 €** |

---

## 🔗 Matrice des Dépendances

```
S1-S2 ──┬──> S3-S4 (PoC Camion)
        ├──> S5-S6 (PoC Drone)
        └──> S7 (Backend)

S3-S4 ──┬──> S8 (Orchestrateur)
        └──> S9 (Simulation)

S5-S6 ──┬──> S8 (Orchestrateur)
        └──> S9 (Simulation)

S7 ──────> S8 (Orchestrateur) ──> S9 (Simulation) ──> S10 (Mobile) ──> S11 (Tests) ──> S12 (Déploiement)
```

---

## ⚠️ Risques Globaux

| Risque | Probabilité | Impact | Mitigation | Phase关联 |
|--------|-------------|--------|------------|----------|
| Évolutions réglementaires drones/camions autonomes | Moyenne | Élevé | Veille réglementaire mensuelle | S5-S6 |
| Retard procurement hardware | Moyenne | Élevé | Commandes S1, relations fournisseurs | S1-S2 |
| Problèmes d'intégration multiréseau | Moyenne | Moyen | Tests réseau dès S3 | S3-S4 |
| Cybersécurité | Faible | Critique | Audit externe, zero-trust architecture | S11 |
| Budget dépassement | Moyenne | Moyen | Buffer 15%, priorisation backlog | Global |

---

## ✅ Jalons Résumé

| Jalon | Semaine | Critère |
|-------|---------|---------|
| **M1** : Architecture validée | S2 | SPEC.md + ARCH.md validés |
| **M2** : Prototype Camion + Drone | S6 | PoC fonctionnels en lab |
| **M3** : Orchestration en place | S8 | Tests intégration OK |
| **M4** : Démo end-to-end | S12 | Déploiement pré-prod validé |

---

## 📋 Prochaines Étapes

1. **Sprint 0 (pré-S1)** : Kick-off projet, procurement capteurs/drones
2. **Semaine 1** : Lancement Phase 1, premières sessions architecture
3. **Revue bi-hebdo** : Todos les 15 jours avec stakeholder

---

*Document généré par le Chef de Projet Senior Robotique*
*Dernière mise à jour : 31 mars 2026*