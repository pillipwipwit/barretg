# Barres TG — Recette modulable

PWA standalone pour formuler des barres protéinées maison orientées axe TG (triglycérides) avec substitution d'ingrédients et recalcul automatique des macros.

## Fonctionnalités

- **Substitutions d'ingrédients** : WPI hydrolysé ↔ pois+riz 70/30, beurre de noisette ↔ cacahuète ↔ amande, poudre d'amandes ↔ macadamia ↔ pistache ↔ coco
- **Recalcul automatique** : la quantité de protéine en poudre s'ajuste pour maintenir la cible de protéines/barre
- **Affichage double** : grammes + cuillères à soupe (densités spécifiques par ingrédient)
- **Format ajustable** : 4 à 14 barres par lot
- **Garde-fou 30 % P** : badge couleur selon la part calorique des protéines
- **PWA installable** : fonctionne hors-ligne, ajout à l'écran d'accueil
- **Persistance locale** : les réglages sont conservés via localStorage

## Stack

HTML/CSS/JS vanilla, zéro dépendance. Service Worker pour cache offline. Manifest pour installation.

## Déploiement

### Vercel (recommandé)

```bash
git clone <repo-url>
cd barres-tg
vercel
```

Ou via l'UI Vercel : import GitHub repo, framework "Other", build command vide, output directory vide.

### GitHub Pages

```bash
# Settings → Pages → Branch: main, folder: / (root)
```

### Local

```bash
python3 -m http.server 8000
# puis http://localhost:8000
```

## Structure

```
.
├── index.html         # App complète (HTML+CSS+JS inline)
├── manifest.json      # Métadonnées PWA
├── service-worker.js  # Cache offline
├── vercel.json        # Headers + cleanUrls
└── README.md
```

## Données nutritionnelles

Valeurs par 100g issues de :
- Étiquettes Bulk (WPI hydrolysé, beurre de noisette)
- Table Ciqual 2020 (ANSES)
- USDA FoodData Central
- Spec fabricant (sirop Nick's, glycine)

Densités c. à soupe basées sur mesures empiriques (1 tbsp ≈ 15 ml).

## Personnalisation

Toutes les données nutrition sont dans l'objet `NUTRITION` en haut du `<script>` dans `index.html`. Pour ajouter un ingrédient, ajouter une entrée et l'inclure dans `SCHEMA`.

## Licence

Usage personnel. Code librement réutilisable.
