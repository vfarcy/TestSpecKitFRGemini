# Plan d’implémentation : [FONCTIONNALITÉ]

**Branche** : `[###-nom-fonctionnalité]` | **Date** : [DATE] | **Spec** : [lien]
**Entrée** : Spécification de la fonctionnalité depuis `/specs/[###-nom-fonctionnalité]/spec.md`

**Remarque** : Ce modèle est rempli par la commande `/speckit.plan`. Voir `.specify/templates/commands/plan.md` pour le workflow d’exécution.

## Résumé

[Extrait de la spec : exigence principale + approche technique issue de la recherche]

## Contexte technique

<!--
  ACTION REQUISE : Remplacez le contenu de cette section par les détails techniques
  du projet. La structure ici est indicative pour guider l’itération.
-->

**Langage/Version** : [ex : Python 3.11, Swift 5.9, Rust 1.75 ou À CLARIFIER]  
**Dépendances principales** : [ex : FastAPI, UIKit, LLVM ou À CLARIFIER]  
**Stockage** : [si applicable, ex : PostgreSQL, CoreData, fichiers ou N/A]  
**Tests** : [ex : pytest, XCTest, cargo test ou À CLARIFIER]  
**Plateforme cible** : [ex : serveur Linux, iOS 15+, WASM ou À CLARIFIER]
**Type de projet** : [mono/web/mobile – détermine la structure source]  
**Objectifs de performance** : [spécifique au domaine, ex : 1000 req/s, 10k lignes/sec, 60 fps ou À CLARIFIER]  
**Contraintes** : [spécifique au domaine, ex : <200ms p95, <100Mo mémoire, offline ou À CLARIFIER]  
**Échelle/Périmètre** : [spécifique au domaine, ex : 10k utilisateurs, 1M LOC, 50 écrans ou À CLARIFIER]

## Vérification de la constitution

*PORTE : Doit être validée avant la recherche Phase 0. À revalider après la conception Phase 1.*

[Portes déterminées selon le fichier de constitution]

## Structure du projet

### Documentation (cette fonctionnalité)

```text
specs/[###-fonctionnalité]/
├── plan.md              # Ce fichier (résultat de la commande /speckit.plan)
├── research.md          # Résultat Phase 0 (/speckit.plan)
├── data-model.md        # Résultat Phase 1 (/speckit.plan)
├── quickstart.md        # Résultat Phase 1 (/speckit.plan)
├── contracts/           # Résultat Phase 1 (/speckit.plan)
└── tasks.md             # Résultat Phase 2 (/speckit.tasks – PAS créé par /speckit.plan)
```

### Code source (racine du dépôt)
<!--
  ACTION REQUISE : Remplacez l’arborescence ci-dessous par la structure concrète
  pour cette fonctionnalité. Supprimez les options non utilisées et développez la structure choisie avec les vrais chemins (ex : apps/admin, packages/quelquechose). Le plan livré ne doit pas inclure les labels Option.
-->

```text
# [À SUPPRIMER SI NON UTILISÉ] Option 1 : Projet unique (DÉFAUT)
src/
├── models/
├── services/
├── cli/
└── lib/

tests/
├── contract/
├── integration/
└── unit/

# [À SUPPRIMER SI NON UTILISÉ] Option 2 : Application web (si "frontend" + "backend" détectés)
backend/
├── src/
│   ├── models/
│   ├── services/
│   └── api/
└── tests/

frontend/
├── src/
│   ├── components/
│   ├── pages/
│   └── services/
└── tests/

# [À SUPPRIMER SI NON UTILISÉ] Option 3 : Mobile + API (si "iOS/Android" détecté)
api/
└── [identique à backend ci-dessus]

ios/ ou android/
└── [structure spécifique plateforme : modules de fonctionnalité, flux UI, tests plateforme]
```

**Décision de structure** : [Documentez la structure retenue et référencez les vrais
répertoires capturés ci-dessus]

## Suivi de la complexité

> **À remplir UNIQUEMENT si la vérification de constitution détecte des violations à justifier**

| Violation | Pourquoi nécessaire | Alternative plus simple rejetée car |
|-----------|--------------------|-------------------------------------|
| [ex : 4e projet] | [besoin actuel] | [pourquoi 3 projets insuffisants] |
| [ex : pattern Repository] | [problème spécifique] | [pourquoi accès DB direct insuffisant] |
```
