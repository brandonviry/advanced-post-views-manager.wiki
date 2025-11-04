

Le plugin expose le shortcode `[apvm_view]` pour afficher vos vues.

## Exemples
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

## Attributs disponibles
- `id` — identifiant de la vue (obligatoire)
- `show_filters` — affiche les filtres (true/false, défaut: false)
- `show_pagination` — affiche la pagination (true/false, défaut: true)
- `pagination_type` — "numbered", "load_more", "infinite" (défaut: numbered)
- `posts_per_page` — nombre d’articles (défaut: 10)
- `category` — filtre par slug de catégorie
- `tag` — filtre par slug de tag
- `author` — filtre par auteur (username)
- `orderby` — "date", "title", "modified" (défaut: date)
- `order` — "ASC" ou "DESC" (défaut: DESC)
