

## CSS généré non appliqué (BUG-006)
Symptômes: styles du Design Builder inactifs sur le frontend.

Actions:
- Vérifier l’ordre de chargement des styles (thème/plug-ins > APVM)
- Re-générer/enregistrer depuis le Design Builder
- Vider les caches (plugins de cache/CDN)

## Pagination/filtrage ne réagit pas
- Confirmer `show_pagination`/`show_filters`
- Regarder la console (erreurs JS)
- Conflits possibles avec scripts tiers

## Performance
- Préférer "Load More" ou "Infinite" pour de longues listes
- Optimiser images (thumbnails), réduire le DOM

## Environnement minimal
- WordPress ≥ 5.8, PHP ≥ 7.4
