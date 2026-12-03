# sidestudio-media

Vidéos et images de l'accueil de [sidestudio.be](https://sidestudio.be), servies par le CDN jsDelivr
(l'hébergement du site est limité à 10 Mo).

- `v5/d/` : version ordinateur (1600×900), `v5/m/` : version téléphone (810×1440).
- `intro.mp4` : plan d'ouverture ; `t<k>.mp4` : mouvement de l'arrêt k vers k+1 ; `r<k>.mp4` : le même à l'envers ;
  `s<k>.jpg` : image de l'arrêt k (secours).
- Adresse : `https://cdn.jsdelivr.net/gh/kevinjouret/sidestudio-media@<commit>/v5/...`, épinglée sur l'identifiant complet
  du commit des vidéos (immuable, gardé en cache par le CDN). Nouvelles vidéos = nouveau commit, puis mettre à jour
  `MEDIA` dans `public/v5/js/player.js` du site.

Rendu à partir de la scène 3D de `kevinjouret/sidestudio-site` (`tools/studio/`, mode `?studio`).
