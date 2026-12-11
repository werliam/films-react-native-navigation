[English](README.en.md)

# Application mobile Films avec React Native

Application mobile sur le thème des films : liste, détails, favoris, profil, paramètres et aide, reliés par la navigation (écrans dans `screens/`).

## Contexte

- **Cours** : Applications multiplateformes
- **Session** : Hiver 2027
- **Établissement** : Collège Ahuntsic (AEC Programmation web)

## Travail d'équipe

Travail d'équipe : 100% William Duplessis

Base fournie par le prof : application vide React Native avec Expo et React Navigation.

## Fonctionnalités

- **Liste des films** : affichage d'une liste de films
- **Détails du film** : visualisation des informations détaillées d'un film
- **Favoris** : gestion des films favoris
- **Profil** : informations utilisateur
- **Paramètres** : configuration de l'application
- **Aide** : guide d'utilisation
- **Navigation** : navigation fluide entre les écrans via React Navigation

## Technologies

- React Native
- Expo
- React Navigation (Bottom Tabs, Drawer, Native Stack)
- JavaScript

## Lancer le projet

```bash
npm install
npx expo start
```

Le code est à la racine du dépôt.

## Structure

- `App.js` - Point d'entrée principal
- `index.js` - Configuration Expo
- `screens/` - Tous les écrans de l'application
  - `AideScreen.js`
  - `DetailsFilmScreen.js`
  - `FavorisScreen.js`
  - `ListeFilmsScreen.js`
  - `ParametresScreen.js`
  - `ProfilScreen.js`
- `assets/` - Ressources statiques (images, icônes)

## Licence

MIT (voir [LICENSE](LICENSE))

---

Auteur : William Duplessis