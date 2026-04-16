# Architecture - NoSAP Showcase

## Vue d'ensemble

```text
+------------------------+
| Frontend React + Vite  |
| (UI metier)            |
+-----------+------------+
            |
            | HTTPS / JSON
            v
+-----------+------------+
| API Spring Boot        |
| Controllers REST       |
+-----------+------------+
            |
            v
+-----------+------------+
| Services metier        |
| validation + regles    |
+-----------+------------+
            |
            +-------------------------+
            |                         |
            v                         v
+-----------+------------+   +--------+----------------+
| JPA/Hibernate + MySQL  |   | Integrations externes   |
| persistence            |   | SAP S/4HANA (master)    |
+------------------------+   +-------------------------+
```

## Decoupage logique backend

- `transversalData`
- `masterData`
- `transactionData`

Ce decoupage aide a separer les responsabilites, reduire le couplage et faciliter la maintenance.

## Securite

- Authentification par JWT.
- Autorisation par permissions metier (RBAC).
- Verification des droits avant operations critiques.

## Fiabilite metier

- Validation des donnees entrantes.
- Gestion d'erreurs centralisee.
- Traces/logs sur les operations sensibles.

## Donnees sensibles

Dans une version production, secrets et credentials doivent etre externalises via variables d'environnement ou coffre de secrets.
