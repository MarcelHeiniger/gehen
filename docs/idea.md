# Idée & vision — heure-depart

## Problème
Marcel doit faire un nombre d'heures fixe par jour de travail (défaut 5,36 h). Recalculer mentalement l'heure de départ à chaque arrivée — surtout avec une pause à ajouter — est fastidieux et source d'erreurs.

## Solution / proposition de valeur
Une mini-app qui prend l'heure d'arrivée + le temps de travail + une pause, et affiche en gros l'heure de départ, plus un compte à rebours « encore X h XX » et une barre de progression. Un seul fichier HTML, aucune installation, fonctionne hors-ligne.

## Cible / utilisateurs
Marcel, usage personnel, sur son MacBook Air.

## Scope
**Dans le périmètre :**
- Saisie heure d'arrivée (+ bouton « Maintenant »)
- Temps de travail en heures **décimales** (5,36 = 5,36 h) ou format h:mm (5:36)
- Pause en minutes, ajoutée au départ
- Affichage heure de départ + temps restant + barre de progression
- Mémoire des saisies (localStorage) + bouton Réinitialiser
- Favicon chronomètre
- Mode clair/sombre automatique (préférence système)

**Hors périmètre (explicitement) :**
- Pas de serveur, pas de backend, pas de compte
- Pas de multi-utilisateur, pas de synchro cloud
- Pas d'historique des journées

## Contexte & historique
Demandé par Marcel le 2026-07-15. Point d'ambiguïté résolu tôt : « 5,36 » est **décimal** (5,36 h), pas 5 h 36 — sinon il aurait écrit « 5:36 ». Distribution finale par email + bookmark navigateur (Marcel a écarté l'option serveur 24/24 et l'option .app dans le Dock).
