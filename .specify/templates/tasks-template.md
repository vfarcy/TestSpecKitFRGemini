---
description: "Modèle de liste de tâches pour l’implémentation d’une fonctionnalité"
---

# Tâches : [NOM DE LA FONCTIONNALITÉ]

**Entrée** : Documents de conception depuis `/specs/[###-nom-fonctionnalité]/`
**Prérequis** : plan.md (obligatoire), spec.md (obligatoire pour les user stories), research.md, data-model.md, contracts/

**Tests** : Les exemples ci-dessous incluent des tâches de test. Les tests sont OPTIONNELS – n’incluez que si explicitement demandé dans la spécification.

**Organisation** : Les tâches sont regroupées par user story pour permettre une implémentation et des tests indépendants de chaque story.

## Format : `[ID] [P?] [Story] Description`

- **[P]** : Peut être réalisée en parallèle (fichiers différents, pas de dépendance)
- **[Story]** : À quelle user story appartient la tâche (ex : US1, US2, US3)
- Inclure les chemins de fichiers exacts dans les descriptions

## Conventions de chemin

- **Projet unique** : `src/`, `tests/` à la racine du dépôt
- **Web app** : `backend/src/`, `frontend/src/`
- **Mobile** : `api/src/`, `ios/src/` ou `android/src/`
- Les chemins ci-dessous supposent un projet unique – adaptez selon la structure de plan.md

<!-- 
  ============================================================================
  IMPORTANT : Les tâches ci-dessous sont des EXEMPLES pour illustration uniquement.
  
  La commande /speckit.tasks DOIT remplacer ces exemples par de vraies tâches selon :
  - Les user stories de spec.md (avec leurs priorités P1, P2, P3...)
  - Les exigences de la fonctionnalité depuis plan.md
  - Les entités depuis data-model.md
  - Les endpoints depuis contracts/
  
  Les tâches DOIVENT être organisées par user story pour que chaque story puisse être :
  - Implémentée indépendamment
  - Testée indépendamment
  - Livrée comme incrément MVP
  
  NE PAS conserver ces exemples dans le fichier tasks.md généré.
  ============================================================================
-->

## Phase 1 : Initialisation (infrastructure partagée)

**But** : Initialisation du projet et structure de base

- [ ] T001 Créer la structure du projet selon le plan d’implémentation
- [ ] T002 Initialiser le projet [langage] avec les dépendances [framework]
- [ ] T003 [P] Configurer les outils de lint et de formatage

---

## Phase 2 : Fondamentale (prérequis bloquants)

**But** : Infrastructure de base qui DOIT être complète avant toute user story

**⚠️ CRITIQUE** : Aucun travail sur les user stories ne peut commencer avant la fin de cette phase

Exemples de tâches fondamentales (à adapter selon votre projet) :

- [ ] T004 Mettre en place le schéma de base de données et le framework de migrations
- [ ] T005 [P] Implémenter le framework d’authentification/autorisation
- [ ] T006 [P] Mettre en place le routage API et la structure middleware
- [ ] T007 Créer les modèles/entités de base nécessaires à toutes les stories
- [ ] T008 Configurer la gestion des erreurs et la journalisation
- [ ] T009 Mettre en place la gestion de la configuration d’environnement

**Point de contrôle** : Fondation prête – l’implémentation des user stories peut commencer en parallèle

---

## Phase 3 : User Story 1 – [Titre] (Priorité : P1) 🎯 MVP

**But** : [Brève description de ce que cette story apporte]

**Test indépendant** : [Comment vérifier que cette story fonctionne seule]

### Tests pour User Story 1 (OPTIONNEL – seulement si tests demandés) ⚠️

> **REMARQUE : Rédigez ces tests EN PREMIER, assurez-vous qu’ils ÉCHOUENT avant l’implémentation**

- [ ] T010 [P] [US1] Test de contrat pour [endpoint] dans tests/contract/test_[name].py
- [ ] T011 [P] [US1] Test d’intégration pour [parcours utilisateur] dans tests/integration/test_[name].py

### Implémentation pour User Story 1

- [ ] T012 [P] [US1] Créer le modèle [Entité1] dans src/models/[entity1].py
- [ ] T013 [P] [US1] Créer le modèle [Entité2] dans src/models/[entity2].py
- [ ] T014 [US1] Implémenter [Service] dans src/services/[service].py (dépend de T012, T013)
- [ ] T015 [US1] Implémenter [endpoint/fonctionnalité] dans src/[location]/[file].py
- [ ] T016 [US1] Ajouter la validation et la gestion des erreurs
- [ ] T017 [US1] Ajouter la journalisation pour les opérations de la user story 1

**Point de contrôle** : À ce stade, la User Story 1 doit être pleinement fonctionnelle et testable indépendamment

---

## Phase 4 : User Story 2 – [Titre] (Priorité : P2)

**But** : [Brève description de ce que cette story apporte]
**Test indépendant** : [Comment vérifier que cette story fonctionne seule]

### Tests pour User Story 2 (OPTIONNEL – seulement si tests demandés) ⚠️

- [ ] T018 [P] [US2] Test de contrat pour [endpoint] dans tests/contract/test_[name].py
- [ ] T019 [P] [US2] Test d’intégration pour [parcours utilisateur] dans tests/integration/test_[name].py

### Implémentation pour User Story 2

- [ ] T020 [P] [US2] Créer le modèle [Entité] dans src/models/[entity].py
- [ ] T021 [US2] Implémenter [Service] dans src/services/[service].py
- [ ] T022 [US2] Implémenter [endpoint/fonctionnalité] dans src/[location]/[file].py
- [ ] T023 [US2] Intégrer avec les composants de la User Story 1 (si besoin)

**Point de contrôle** : À ce stade, les User Stories 1 ET 2 doivent fonctionner indépendamment

---

## Phase 5 : User Story 3 – [Titre] (Priorité : P3)

**But** : [Brève description de ce que cette story apporte]
**Test indépendant** : [Comment vérifier que cette story fonctionne seule]

### Tests pour User Story 3 (OPTIONNEL – seulement si tests demandés) ⚠️

- [ ] T024 [P] [US3] Test de contrat pour [endpoint] dans tests/contract/test_[name].py
- [ ] T025 [P] [US3] Test d’intégration pour [parcours utilisateur] dans tests/integration/test_[name].py

### Implémentation pour User Story 3

- [ ] T026 [P] [US3] Créer le modèle [Entité] dans src/models/[entity].py
- [ ] T027 [US3] Implémenter [Service] dans src/services/[service].py
- [ ] T028 [US3] Implémenter [endpoint/fonctionnalité] dans src/[location]/[file].py

**Point de contrôle** : Toutes les user stories doivent maintenant être fonctionnelles indépendamment

[Ajoutez d’autres phases user story si besoin, en suivant le même modèle]

---

## Phase N : Finitions & aspects transverses

**But** : Améliorations qui concernent plusieurs user stories

- [ ] TXXX [P] Mises à jour de la documentation dans docs/
- [ ] TXXX Nettoyage du code et refactoring
- [ ] TXXX Optimisation des performances sur toutes les stories
- [ ] TXXX [P] Tests unitaires additionnels (si demandés) dans tests/unit/
- [ ] TXXX Renforcement de la sécurité
- [ ] TXXX Validation du quickstart.md

---

## Dépendances & ordre d’exécution

### Dépendances de phase

- **Initialisation (Phase 1)** : Pas de dépendance – peut commencer immédiatement
- **Fondamentale (Phase 2)** : Dépend de l’initialisation – BLOQUE toutes les user stories
- **User Stories (Phase 3+)** : Dépendent toutes de la fin de la phase fondamentale
  - Les user stories peuvent alors avancer en parallèle (si effectif)
  - Ou séquentiellement par priorité (P1 → P2 → P3)
- **Finitions (Phase finale)** : Dépend de la complétion de toutes les user stories souhaitées

### Dépendances entre user stories

- **User Story 1 (P1)** : Peut commencer après la fondamentale (Phase 2) – Pas de dépendance sur d’autres stories
- **User Story 2 (P2)** : Peut commencer après la fondamentale (Phase 2) – Peut intégrer US1 mais doit rester testable indépendamment
- **User Story 3 (P3)** : Peut commencer après la fondamentale (Phase 2) – Peut intégrer US1/US2 mais doit rester testable indépendamment

### À l’intérieur de chaque user story

- Les tests (si inclus) DOIVENT être écrits et ÉCHOUER avant l’implémentation
- Modèles avant services
- Services avant endpoints
- Implémentation cœur avant intégration
- Story complète avant de passer à la priorité suivante

### Opportunités de parallélisme

- Toutes les tâches d’initialisation marquées [P] peuvent être faites en parallèle
- Toutes les tâches fondamentales marquées [P] peuvent être faites en parallèle (dans la Phase 2)
- Une fois la phase fondamentale terminée, toutes les user stories peuvent démarrer en parallèle (si la capacité de l’équipe le permet)
- Tous les tests d’une user story marqués [P] peuvent être faits en parallèle
- Les modèles d’une story marqués [P] peuvent être faits en parallèle
- Différentes user stories peuvent être traitées en parallèle par différents membres de l’équipe

## Exemple de parallélisme : User Story 1

```bash
# Lancer tous les tests pour la User Story 1 ensemble (si tests demandés) :
Tâche : "Test de contrat pour [endpoint] dans tests/contract/test_[name].py"
Tâche : "Test d’intégration pour [parcours utilisateur] dans tests/integration/test_[name].py"

# Lancer tous les modèles pour la User Story 1 ensemble :
Tâche : "Créer le modèle [Entité1] dans src/models/[entity1].py"
Tâche : "Créer le modèle [Entité2] dans src/models/[entity2].py"
```

---

## Stratégie d’implémentation

### MVP d’abord (User Story 1 seule)

1. Compléter Phase 1 : Initialisation
2. Compléter Phase 2 : Fondamentale (CRITIQUE – bloque toutes les stories)
3. Compléter Phase 3 : User Story 1
4. **STOP et VALIDER** : Tester la User Story 1 indépendamment
5. Déployer/démontrer si prêt

### Livraison incrémentale

1. Compléter Initialisation + Fondamentale → Fondation prête
2. Ajouter User Story 1 → Tester indépendamment → Déployer/Démo (MVP !)
3. Ajouter User Story 2 → Tester indépendamment → Déployer/Démo
4. Ajouter User Story 3 → Tester indépendamment → Déployer/Démo
5. Chaque story ajoute de la valeur sans casser les précédentes

### Stratégie équipe parallèle

Avec plusieurs développeurs :

1. L’équipe termine Initialisation + Fondamentale ensemble
2. Une fois la Fondamentale terminée :
   - Développeur A : User Story 1
   - Développeur B : User Story 2
   - Développeur C : User Story 3
3. Les stories sont complétées et intégrées indépendamment

---

## Notes

- Tâches [P] = fichiers différents, pas de dépendance
- Le label [Story] relie la tâche à une user story pour la traçabilité
- Chaque user story doit pouvoir être complétée et testée indépendamment
- Vérifiez que les tests échouent avant d’implémenter
- Commitez après chaque tâche ou groupe logique
- Arrêtez-vous à chaque point de contrôle pour valider la story indépendamment
- À éviter : tâches vagues, conflits sur le même fichier, dépendances croisées qui cassent l’indépendance
