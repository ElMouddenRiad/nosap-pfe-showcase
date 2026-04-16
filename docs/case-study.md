# Case Study - NoSAP (PFE)

## 1. Probleme

Le cycle commande-livraison impliquait plusieurs etapes sensibles (commande, livraison, pesee, documents) avec des contraintes de securite et de coherence metier.

Enjeux:

- eviter les erreurs de saisie et les incoherences,
- controler qui peut faire quelle action,
- connecter le flux a SAP pour certaines donnees.

## 2. Solution proposee

J'ai contribue a une solution full-stack structuree autour de 3 domaines backend:

- `masterData`: donnees de reference,
- `transactionData`: commandes/livraisons,
- `transversalData`: securite et administration.

Points clefs:

- API REST robustes,
- securite JWT + permissions metier,
- gestion des pesees et documents PDF,
- integration SAP pour la synchronisation de donnees.

## 3. Decisions techniques

- Spring Boot pour fiabilite, modularite et ecosysteme entreprise.
- JPA/Hibernate pour persistence et mapping.
- DTO + validation pour maitriser les contrats d'API.
- React + Vite + MUI pour une UI maintenable.
- RBAC pour limiter les risques operationnels.

## 4. Resultats

- Flux commande-livraison structure de bout en bout.
- Meilleure lisibilite des operations metier.
- Controle d'acces renforce.
- Base technique exploitable pour futures evolutions.

## 5. Limites et ameliorations

- augmenter la couverture de tests automatises,
- ajouter une spec OpenAPI complete,
- renforcer la CI (lint, tests, quality gates),
- industrialiser la gestion des secrets.

## 6. Confidentialite

Cette vitrine est volontairement non intrusive:

- pas de code proprietaire,
- pas de credentials,
- pas de donnees metier sensibles.
