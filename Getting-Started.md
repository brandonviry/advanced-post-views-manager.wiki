
Cette page explique l’installation et la mise en route d’Advanced Post Views Manager.

## Prérequis
- WordPress 5.8 ou supérieur
- PHP 7.4 ou supérieur
- MySQL 5.6+ ou MariaDB 10.1+

## Installation
1. Téléversez le dossier `advanced-post-views-manager` dans `/wp-content/plugins/`
2. Activez l’extension via le menu « Extensions » de WordPress
3. Rendez-vous dans « Post Views » pour créer votre première vue

## Quick Start
### Créer une vue
1. Allez dans **Post Views > All Views**
2. Cliquez sur **Add New View**
3. Renseignez le nom, choisissez le type (Grid, List, Table), configurez « posts per page »
4. Sauvegardez puis copiez le shortcode

### Personnaliser le design
1. Accédez à **Post Views > Design Builder**
2. 7 panneaux disponibles: Global, Card, Image, Typography, Excerpt, Meta, Button
3. Aperçu en direct via iframe, génération CSS en temps réel
4. Sauvegardez les changements

### Afficher la vue (shortcode)
Basique:
```
[apvm_view id="1"]
```

Avancé:
```
[apvm_view id="1"
  show_filters="true"
  show_pagination="true"
  pagination_type="load_more"
  posts_per_page="12"
  category="tech"
  orderby="date"
  order="DESC"]
```

Pour plus de détails, consultez: [Shortcodes](Shortcodes.md)
