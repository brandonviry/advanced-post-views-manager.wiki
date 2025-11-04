

Interface visuelle (React 18) pour personnaliser l’apparence des vues.

## Panneaux (7)
- Global: largeur du conteneur, gap, fond, layout
- Card: fond, bordures, padding, ombre
- Image: hauteur, fit, border-radius, effets hover
- Typography: tailles, poids, couleurs des titres et textes
- Excerpt: style du texte d’aperçu
- Meta: auteur, date, catégories (styles)
- Button: bouton « Lire la suite » (styles)

## Fonctionnement
- Aperçu en direct via iframe
- Génération CSS en temps réel
- Sauvegarde des réglages depuis l’UI

## Conseils de design
- Cohérence: conserver une palette réduite (2–3 couleurs clés)
- Lisibilité: limiter le nombre de familles de polices
- Hiérarchie: tailles/titres clairs, espacements réguliers

## Problème connu
- BUG-006: le CSS peut ne pas s’appliquer sur le frontend
  - Contournement: s’assurer que les styles générés chargent après ceux du thème/plug-ins; re-générer/enregistrer dans le builder
