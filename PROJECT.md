---
agency_project_id: 01a0572c-02c3-7c58-8659-736910c80484
agency_slug: gehen
---

# gehen — Dossier projet

> **POINT D'ENTRÉE.** Ce fichier + les liens ci-dessous contiennent **tout** ce qu'il faut
> pour reprendre ce projet. Un dev externe qui dézippe ce dossier n'a **rien** à chercher
> ailleurs (ni vault, ni API, ni Slack) : idée, infra, status, todo, definition of done.
>
> **STATUS : live/production**
> **Dernière mise à jour : 2026-07-16** (par « update le projet »)

---

## 1. En une ligne
Petite app perso (un seul fichier HTML) pour Marcel : il saisit son heure d'arrivée + son temps de travail + une pause éventuelle, et l'app affiche à quelle heure il peut partir.

## 2. Idée & vision
Marcel doit travailler X heures par jour (défaut 5,36 h en décimal). Il veut, sur son MacBook Air, entrer l'heure d'arrivée et voir immédiatement l'heure de départ, avec une pause optionnelle. Zéro friction, zéro dépendance, tout en local.
→ Détail : [`docs/idea.md`](docs/idea.md)

## 3. Infrastructure
Fichier HTML statique unique, aucune dépendance, aucun build, aucun serveur. Tourne dans le navigateur du MacBook. État mémorisé via `localStorage`. Distribué par email (msmtp), Marcel a bookmarké la page dans ses navigateurs.
→ Détail : [`docs/infrastructure.md`](docs/infrastructure.md)
→ Accès/creds : **aucun** (pas de secret pour ce projet).

## 4. Où en est le projet (status)
Livré et utilisé. v1.3 : calcul de l'heure de départ, switch h:mm ⇄ décimal pour le temps de travail, pause en minutes **ou** en plage « de → à », mémoire des saisies, favicon chronomètre, Réinitialiser qui garde le temps de travail. Marcel l'a bookmarqué dans tous ses navigateurs — pas de distribution supplémentaire nécessaire.
→ Détail : [`docs/status.md`](docs/status.md)

## 5. Ce qui reste à faire (todo)
Rien de bloquant. Backlog optionnel : vraie app macOS avec icône Dock custom, thème, presets multiples de temps de travail.
→ Détail : les tâches vivent dans le registre app.agency-atelier.ch (projet gehen)

## 6. Definition of Done
L'app calcule correctement l'heure de départ (arrivée + temps de travail décimal ou h:mm + pause), mémorise les saisies, et fonctionne hors-ligne dans un navigateur sans installation.
→ Détail : [`docs/definition-of-done.md`](docs/definition-of-done.md)

## 7. Démarrer (dev)
Voir [`README.md`](README.md). Résumé : `open index.html`. Aucune install, aucun build.

## 8. Historique des décisions
[`docs/decisions/`](docs/decisions/) — une décision = un fichier (ADR « pourquoi X »).
Plans d'implémentation : [`docs/plans/`](docs/plans/).

---

### Convention de mise à jour
Ce dossier est **la source de vérité** du projet. Quand Marcel dit **« update le projet »** :
Nat pull l'état live (API tâches + travail de la session), réconcilie, et réécrit
les sections 4-5-6 + la date ci-dessus. Le dossier est **toujours zip-ready** ensuite.
