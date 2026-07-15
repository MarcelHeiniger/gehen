# 0001 — Distribution : email + bookmark navigateur

**Date :** 2026-07-15
**Statut :** accepté

## Contexte
Le code vit sur le Mac mini (allumé 24/24), mais Marcel utilise l'app sur son MacBook Air. Il fallait un moyen d'y accéder depuis le laptop. Options envisagées :
1. Serveur HTTP permanent sur le Mac mini, exposé via Tailscale, page épinglée au Dock.
2. Déploiement web public sur un domaine (Coolify).
3. Fichier local envoyé par email, bookmarké dans le navigateur.

## Décision
Option 3. Marcel a une copie locale de `index.html`, bookmarkée dans tous ses navigateurs. Aucun serveur, aucune dépendance réseau.

## Pourquoi
- Marcel a explicitement dit ne pas avoir besoin d'un accès 24/24.
- App 100 % statique + localStorage → aucune raison d'un backend.
- Fonctionne hors-ligne, zéro coût, zéro maintenance d'infra.

## Conséquences
- Une nouvelle version = ré-envoyer le fichier par email ; Marcel remplace sa copie locale.
- La mémoire (localStorage) est liée au navigateur du MacBook et n'est pas synchronisée entre navigateurs.
- Le favicon chronomètre n'apparaît que dans l'onglet du navigateur, pas dans le Dock (le wrapper `.app` montre l'icône HTML générique).
