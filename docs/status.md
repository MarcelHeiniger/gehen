# Status — gehen

**STATUS : live/production**  <!-- idée → en construction → live/production → maintenance → archivé -->
**Dernière mise à jour : 2026-07-20**

## Résumé
Livré et en usage. App fonctionnelle (v1.5), hébergée gratuitement sur **Cloudflare Pages → https://gehen.pages.dev** (le `file://` local + `.app` restent utilisables). Code source public sur **https://github.com/MarcelHeiniger/gehen** (partagé à GEWA). Aucun bug ouvert, aucune tâche bloquante.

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
- [x] Switch h:mm ⇄ décimal (conversion qui préserve la durée) — v1.3
- [x] Plage de pause « de → à » en plus de la box minutes (auto-calcul, pilote la box) — v1.3
- [x] i18n DE/FR/EN : détection navigateur + switch de langue, défaut DE ; choix persisté — v1.4 — 2026-07-20
- [x] Hébergement gratuit **Cloudflare Pages** (`gehen.pages.dev`, projet Pages `gehen`, deploy wrangler) — 2026-07-20
- [x] Renommage projet `heure-depart` → `gehen` (dossier, slug, paths, `.app`, clé localStorage `gehen-v1`) — v1.5 — 2026-07-20
- [x] Repo GitHub **public** `MarcelHeiniger/gehen` (partagé à GEWA) — 2026-07-20
- [x] Commentaires du code en **anglais** (dev language, lisibilité junior/GEWA) — 2026-07-20

## En cours
- (rien)

## Bloqué / en attente
- (rien)

## Décisions récentes
- 2026-07-20 : projet renommé **gehen** + code source **public** sur GitHub (partagé à GEWA). Commentaires du code en **anglais** ; docs projet restent en français.
- 2026-07-20 : hébergement = **Cloudflare Pages** gratuit (`gehen.pages.dev`), en plus du `file://`/`.app` local. Deploy manuel wrangler (pas de CI git↔Pages).
- 2026-07-20 : **i18n DE/FR/EN** — détection navigateur, défaut DE si le navigateur n'est ni de/fr/en, switch manuel persisté.
- 2026-07-16 : le format du temps de travail devient un **switch explicite** (h:mm ⇄ décimal) — Marcel travaille en fait 5:36 (h:mm), pas 5,36 décimal. Le switch convertit la valeur en préservant la durée réelle. Défaut = h:mm « 5:36 ». Voir `decisions/0002-switch-format-et-plage-pause.md`.
- 2026-07-15 : distribution = email + bookmark navigateur (pas de serveur 24/24, pas de .app Dock). Voir `decisions/0001-distribution-email-bookmark.md`.
