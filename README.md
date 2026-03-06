# Projet 1 — Bibliothèque (SQL Server)
## Résumé
Gestion d'une bibliothèque : livres, exemplaires, auteurs, catégories, usagers,
bibliothécaires, emprunts/retours.
## Technologies- SGBD:SQLServer 2022 (Developer)- Outils : SSMS / Azure Data Studio- Modélisation : MERISE (MCD → MLD →MPD)d'après le cours
## Installation
1. Exécuter sql/00_create_schema.sql
2. Charger les données sql/10_insert_sample_data.sql
3. Créer la vue sql/01_create_views.sql
4. Lancer les requêtes sql/20_queries_required.sql
## Contenu- /sql : DDL, DML, requêtes, vues- /docs/diagrams : MER.png, MLD.png, MPD.png (à déposer)- /deploy/docker-compose.yml (optionnel)
## Notes- Contraintes d’intégrité (PK/FK, CHECK, UNIQUE) et index sur FKs.- Vue V_EmpruntsEnRetard pour le suivi métier.
