
# Spécification de la fonctionnalité : [NOM DE LA FONCTIONNALITÉ]

**Branche de la fonctionnalité** : `[###-nom-fonctionnalité]`  
**Créé le** : [DATE]  
**Statut** : Brouillon  
**Entrée** : Description utilisateur : "$ARGUMENTS"

## Scénarios utilisateur & tests *(obligatoire)*

<!--
  IMPORTANT : Les user stories doivent être PRIORISÉES comme des parcours utilisateur classés par importance.
  Chaque user story/parcours doit être TESTABLE INDÉPENDAMMENT – c’est-à-dire que si vous implémentez UNE SEULE d’entre elles,
  vous devez avoir un MVP (Produit Minimum Viable) qui apporte de la valeur.
  
  Attribuez des priorités (P1, P2, P3, etc.) à chaque story, P1 étant la plus critique.
  Considérez chaque story comme une tranche fonctionnelle indépendante pouvant être :
  - Développée indépendamment
  - Testée indépendamment
  - Déployée indépendamment
  - Démontrée aux utilisateurs indépendamment
-->

### User Story 1 – [Titre court] (Priorité : P1)

[Décrivez ce parcours utilisateur en langage simple]

**Pourquoi cette priorité** : [Expliquez la valeur et la raison de ce niveau de priorité]

**Test indépendant** : [Décrivez comment cela peut être testé indépendamment – ex : « Peut être entièrement testé par [action spécifique] et apporte [valeur spécifique] »]

**Scénarios d’acceptation** :

1. **Étant donné** [état initial], **Quand** [action], **Alors** [résultat attendu]
2. **Étant donné** [état initial], **Quand** [action], **Alors** [résultat attendu]

---

### User Story 2 – [Titre court] (Priorité : P2)

[Décrivez ce parcours utilisateur en langage simple]

**Pourquoi cette priorité** : [Expliquez la valeur et la raison de ce niveau de priorité]

**Test indépendant** : [Décrivez comment cela peut être testé indépendamment]

**Scénarios d’acceptation** :

1. **Étant donné** [état initial], **Quand** [action], **Alors** [résultat attendu]

---

### User Story 3 – [Titre court] (Priorité : P3)

[Décrivez ce parcours utilisateur en langage simple]

**Pourquoi cette priorité** : [Expliquez la valeur et la raison de ce niveau de priorité]

**Test indépendant** : [Décrivez comment cela peut être testé indépendamment]

**Scénarios d’acceptation** :

1. **Étant donné** [état initial], **Quand** [action], **Alors** [résultat attendu]

---

[Ajoutez d’autres user stories si besoin, chacune avec une priorité]

### Cas limites

<!--
  ACTION REQUISE : Le contenu de cette section est un exemple.
  Complétez avec les vrais cas limites.
-->

- Que se passe-t-il lorsque [condition limite] ?
- Comment le système gère-t-il [scénario d’erreur] ?

## Exigences *(obligatoire)*

<!--
  ACTION REQUISE : Le contenu de cette section est un exemple.
  Complétez avec les vraies exigences fonctionnelles.
-->

### Exigences fonctionnelles

- **FR-001** : Le système DOIT [capacité spécifique, ex : « permettre aux utilisateurs de créer un compte »]
- **FR-002** : Le système DOIT [capacité spécifique, ex : « valider les adresses email »]  
- **FR-003** : Les utilisateurs DOIVENT pouvoir [interaction clé, ex : « réinitialiser leur mot de passe »]
- **FR-004** : Le système DOIT [exigence de données, ex : « persister les préférences utilisateur »]
- **FR-005** : Le système DOIT [comportement, ex : « journaliser tous les événements de sécurité »]

*Exemple pour marquer une exigence floue :*

- **FR-006** : Le système DOIT authentifier les utilisateurs via [À CLARIFIER : méthode d’authentification non précisée – email/mot de passe, SSO, OAuth ?]
- **FR-007** : Le système DOIT conserver les données utilisateur pendant [À CLARIFIER : durée de rétention non précisée]

### Entités clés *(à inclure si la fonctionnalité implique des données)*

- **[Entité 1]** : [Ce qu’elle représente, attributs clés sans implémentation]
- **[Entité 2]** : [Ce qu’elle représente, relations avec d’autres entités]

## Critères de succès *(obligatoire)*

<!--
  ACTION REQUISE : Définir des critères de succès mesurables.
  Ceux-ci doivent être agnostiques à la technologie et mesurables.
-->

### Résultats mesurables

- **SC-001** : [Métrique mesurable, ex : « Les utilisateurs peuvent créer un compte en moins de 2 minutes »]
- **SC-002** : [Métrique mesurable, ex : « Le système gère 1000 utilisateurs simultanés sans dégradation »]
- **SC-003** : [Métrique de satisfaction, ex : « 90% des utilisateurs accomplissent la tâche principale du premier coup »]
- **SC-004** : [Métrique métier, ex : « Réduire de 50% les tickets de support liés à [X] »]
