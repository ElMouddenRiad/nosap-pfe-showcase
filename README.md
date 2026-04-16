# NoSAP - PFE Showcase (Public)

[![Status](https://img.shields.io/badge/status-showcase_public-blue)](#)
[![Codebase](https://img.shields.io/badge/source-private-red)](#confidentialite)
[![Domain](https://img.shields.io/badge/domain-logistics%20%26%20sales-darkgreen)](#)

Repository vitrine de mon projet de fin d'etudes (stage PFE) réalisé en 2024 en Genie Logiciel.

Le code source complet est prive (propriete entreprise), mais cette vitrine presente l'architecture, les decisions techniques, les flux metier et les competences mobilisees.

## Table des matieres

- [Contexte](#contexte)
- [Objectifs](#objectifs)
- [Fonctionnalites](#fonctionnalites)
- [Architecture](#architecture)
- [Stack technique](#stack-technique)
- [Resultats et impacts](#resultats-et-impacts)
- [Documentation complementaire](#documentation-complementaire)
- [Confidentialite](#confidentialite)
- [Competences mises en oeuvre](#competences-mises-en-oeuvre)
- [Presentation en entretien](#presentation-en-entretien)

## Contexte

NoSAP est une application metier qui couvre le cycle commande-livraison dans un contexte industriel:

- saisie et suivi de commandes,
- creation et suivi des livraisons,
- operations de pesee (entree/sortie),
- generation de documents PDF metier,
- gestion de donnees de reference,
- integration d'un SI externe (SAP S/4HANA).

## Objectifs

- Fiabiliser les operations metier critiques.
- Securiser les acces avec authentification et permissions fines.
- Structurer le backend autour de domaines coherents.
- Proposer une interface utilisateur exploitable en production.
- Faciliter l'integration avec SAP pour la master data.

## Fonctionnalites

- Authentification JWT et gestion des utilisateurs.
- Autorisation par role/permission (RBAC).
- API REST de gestion des commandes et livraisons.
- Gestion des pesees et controle du cycle de livraison.
- Generation de bons (PDF) cote backend.
- Synchronisation de donnees de reference depuis SAP.

## Architecture

Vue globale (high level):

```text
React + Vite (UI)
        |
REST API (Spring Boot)
        |
Services metier + validation + securite (JWT/RBAC)
        |
JPA/Hibernate (MySQL)
        |
Integrations externes (SAP S/4HANA)
```

Details: voir `docs/architecture.md`.

## Stack technique

### Backend

- Java 17
- Spring Boot 3
- Spring Web, Spring Data JPA, Spring Security
- JWT
- Hibernate / Envers
- iText (generation PDF)
- OData / Jersey (integration)
- MySQL

### Frontend

- React 18
- Vite
- React Router
- Material UI
- CSS Modules / styled-components

## Resultats et impacts

- Centralisation d'un flux metier multi-etapes.
- Reduction des manipulations manuelles sur le cycle commande-livraison.
- Mise en place de controles de securite et de tracabilite.
- Base technique exploitable pour evolutions futures.

## Documentation complementaire

- Etude de cas: `docs/case-study.md`
- Decisions d'architecture: `docs/architecture.md`
- Captures d'ecran anonymisees: `docs/screenshots/`

## Confidentialite

Ce repository ne contient pas le code source proprietaire de l'entreprise.

Ce qui est public ici:

- description fonctionnelle et technique,
- architecture et decisions de conception,
- retour d'experience projet.

Ce qui n'est pas public:

- implementation detaillee,
- donnees/metadonnees sensibles,
- secrets et acces SI.

## Competences mises en oeuvre

- Architecture full-stack en contexte industriel.
- Conception d'API REST et modelisation de domaines metier.
- Securite applicative (authn/authz).
- Integration SI externe (SAP).
- Gestion documentaire (PDF), validation et robustesse backend.
- Collaboration et execution en environnement entreprise.

## Presentation en entretien

Je peux presenter en detail:

- les choix d'architecture,
- les compromis techniques,
- la gestion des risques (securite, confidentialite, qualite),
- la demarche de delivery du besoin metier a la solution.
