# Patterson Dentaire Québec — site statique

Site en HTML et CSS. La page d’accueil, les pages de catégories et les quatre pages de promotion utilisent les images locales du dossier `assets/ImgPattersonDentaire/`.

## Pages

- `index.html` : accueil et huit cartes cliquables
- `marchandises.html` et `equipements.html` : catégories
- `promotions.html` : promotions en vedette
- `promotion_0.html` à `promotion_3.html` : pages avec le guide PDF correspondant (`assets/promotion_0.pdf` à `assets/promotion_3.pdf`)
- `manuel.html` : document PDF de démonstration

## Publier sur GitHub Pages

1. Téléversez le contenu de ce dossier à la racine d’un dépôt GitHub.
2. Dans **Settings → Pages**, choisissez **Deploy from a branch**.
3. Sélectionnez la branche `main` et le dossier `/ (root)`, puis enregistrez.
4. Après le déploiement, ouvrez l’adresse GitHub Pages fournie par GitHub.

## Pointer les images

Les pages de promotion affichent les PDF intégrés dans `assets/`. Les fichiers supplémentaires `promotion_Pttrsn_UNITES.png` et `promotion_Strategy.pdf` sont aussi accessibles dans la section repliable de chacune des quatre pages.

Les pages utilisent des chemins relatifs, par exemple :

```html
<img src="assets/ImgPattersonDentaire/img_3.png" alt="Équipement dentaire">
```

Gardez le dossier `assets/ImgPattersonDentaire/` à la racine du site et respectez exactement les majuscules, minuscules et extensions des noms de fichiers. Avec GitHub Pages, le même chemin relatif fonctionne sur le site publié. N’utilisez pas un chemin local tel que `/home/...`.
