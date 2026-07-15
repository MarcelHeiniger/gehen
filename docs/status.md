# Status — heure-depart

**STATUS : live/production**  <!-- idée → en construction → live/production → maintenance → archivé -->
**Dernière mise à jour : 2026-07-15** (via « update le projet »)

## Résumé
Livré et en usage. App fonctionnelle (v1.2), bookmarkée par Marcel dans tous ses navigateurs. Aucun bug ouvert, aucune tâche bloquante.

## Fait
- [x] Calcul heure de départ = arrivée + temps de travail + pause
- [x] Temps de travail en décimal (5,36) OU h:mm (5:36), avec aperçu de conversion en direct
- [x] Bouton « Maintenant » pour l'heure d'arrivée
- [x] Pause en minutes
- [x] Compte à rebours « encore X h XX » + barre de progression (transform, pas de layout thrash)
- [x] Mémoire des saisies (localStorage)
- [x] Réinitialiser qui **garde** le temps de travail (efface arrivée + pause) — v1.2
- [x] Favicon chronomètre — v1.1
- [x] Mode clair/sombre auto
- [x] Container projet standardisé (skeleton) — 2026-07-15

## En cours
- (rien)

## Bloqué / en attente
- (rien)

## Décisions récentes
- 2026-07-15 : distribution = email + bookmark navigateur (pas de serveur 24/24, pas de .app Dock). Voir `decisions/0001-distribution-email-bookmark.md`.
- 2026-07-15 : « 5,36 » interprété comme décimal, pas h:mm.
