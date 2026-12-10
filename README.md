# Patterson Dentaire Québec — site statique

Site en HTML et CSS. Toutes les pages affichent le logo Patterson à gauche et une navigation directe à droite, incluant les quatre pages de promotion. Les images proviennent du dossier `assets/ImgPattersonDentaire/`.

## Pages

- `index.html` : accueil et huit cartes cliquables
- `marchandises.html` et `equipements.html` : catégories
- `promotions.html` : promotions en vedette
- `promotion_0.html` à `promotion_3.html` : pages avec le guide PDF correspondant (`assets/promotion_0.pdf` à `assets/promotion_3.pdf`)
- `manuel.html` : document PDF de démonstration

## Publier sur GitHub Pages

1. Racine d’un dépôt GitHub.
2. **Settings → Pages**, **Deploy from a branch**.
3. Branche `main` et le dossier `/ (root)`, puis enregistrez.
4. Après le déploiement, GitHub.

## Pointer les images

Les pages de promotion affichent les PDF intégrés

```html
<img src="assets/ImgPattersonDentaire/img_3.png" alt="Équipement dentaire">
```
