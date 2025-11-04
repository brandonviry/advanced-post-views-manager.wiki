# Architecture

Vue d’ensemble technique.

## Stack
- Frontend (admin): React 18 (Design Builder)
- Backend: PHP orienté objet, WordPress REST API
- Build: @wordpress/scripts, Webpack (côté plugin)
- JS: ES6+, AJAX
- CSS: moderne, minifié, scoping contrôlé

## Composants majeurs
- Gestionnaire de vues (CRUD admin)
- Design Builder (7 panneaux, preview iframe, génération CSS)
- Moteur d’affichage (Grid/List/Table) + responsive
- Filtres + Recherche AJAX
- Pagination (numbered / load more / infinite)
- Shortcode `[apvm_view]`

## API (extraits)
- 4 endpoints REST (pour le builder et les réglages)
- Auth & permissions WordPress respectées

## Données & perf
- Cache et requêtes optimisées
- Intersection Observer pour l’infinite scroll

