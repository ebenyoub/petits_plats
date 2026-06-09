# Les Petits Plats

Application de recherche de recettes de cuisine développée en JavaScript Vanilla.

L'objectif principal de ce projet était de développer un algorithme de recherche rapide et optimisé pour filtrer un catalogue de recettes en fonction des ingrédients, des appareils et des ustensiles.

## Fonctionnalités

- Recherche principale via une barre de saisie (titre, ingrédients, description).
- Recherche avancée via des tags (Ingrédients, Appareils, Ustensiles).
- Mise à jour instantanée des résultats et des tags disponibles en fonction de la sélection.
- Algorithme de recherche optimisé pour des performances maximales.

## Stack Technique

- HTML / CSS (Sass)
- JavaScript (ES6)
- Webpack
- ESLint

## Installation

```bash
npm install
```

## Compilation

Pour compiler le projet pour la production :

```bash
npm run build
```

Pour compiler le SCSS :

```bash
npm run scss:build
```

## Déploiement

Ce projet est configuré pour se déployer automatiquement sur GitHub Pages via GitHub Actions lors d'un push sur la branche `dev`.
