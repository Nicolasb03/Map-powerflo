# Cuebec ZIPs Finder

Application web interactive pour trouver les codes postaux québécois (ZIP-3 et ZIP-6) dans une zone géographique définie par un polygone.

## Fonctionnalités

- 🗺️ Carte interactive du Québec (Mapbox)
- ✏️ Dessin de polygones personnalisés
- 📍 Recherche d'adresses avec géocodage
- 🔍 Filtrage des codes postaux
- 📋 Copie et export CSV des résultats
- 🎯 Visualisation des zones sélectionnées

## Technologies

- Mapbox GL JS v3.12.0
- Mapbox Draw v1.5.0
- Mapbox Geocoder v5.0.3
- Turf.js v6
- Tailwind CSS

## Utilisation

1. Recherchez une adresse ou naviguez sur la carte
2. Cliquez sur "Draw polygon" pour dessiner une zone
3. Double-cliquez pour terminer le polygone
4. Cliquez sur "Compute" pour trouver les codes postaux
5. Cliquez sur un code postal pour le mettre en surbrillance

## Déploiement

Application statique compatible avec Vercel, Netlify, GitHub Pages, etc.

```bash
# Déployer sur Vercel
vercel
```

## Configuration

La clé API Mapbox est configurée dans `config.js`. Pour utiliser votre propre clé:

1. Créez un compte sur [Mapbox](https://www.mapbox.com/)
2. Remplacez la clé dans `config.js`
3. Configurez les restrictions de domaine dans le dashboard Mapbox

## Données

Les fichiers de données GeoJSON doivent être placés dans le dossier `/data/`:
- `zip_6.js` - Codes postaux à 6 caractères
- `zip_3.js` - Codes postaux à 3 caractères

Format attendu:
```javascript
window.__FSA6_DATA__ = {
  type: "FeatureCollection",
  features: [...]
}
```
