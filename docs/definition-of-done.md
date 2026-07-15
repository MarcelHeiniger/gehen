# Definition of Done — heure-depart

> Les critères objectifs qui disent « c'est fini ».

## DoD projet (Go-Live) — ✅ atteint
Le projet est considéré livré quand :
- [x] Saisie d'une heure d'arrivée (manuelle ou « Maintenant »)
- [x] Temps de travail accepté en décimal (5,36) **et** en h:mm (5:36), sans ambiguïté
- [x] Pause en minutes ajoutée au calcul
- [x] Heure de départ affichée correctement, y compris passage minuit (+1 j)
- [x] Saisies mémorisées entre deux ouvertures (localStorage)
- [x] Réinitialiser conserve le temps de travail
- [x] Fonctionne hors-ligne dans un navigateur, sans installation ni build
- [x] Vérifié en runtime (ouvert dans le navigateur, pas seulement lu)

## DoD par tâche / PR (rappel)
Toute contribution doit :
- [x] Être testée en runtime (ouvrir index.html, vérifier le calcul), pas seulement lue
- [x] Ne pas régresser l'existant
- [x] Bumper le commentaire de version dans `index.html` si comportement changé

## Critères d'acceptation spécifiques
- « 5,36 » → 5,36 h = 5 h 22 (et **non** 5 h 36).
- « 5:36 » → 5 h 36.
- Arrivée 09:00, travail 5,36 h, pause 30 min → départ affiché = 14:52.
