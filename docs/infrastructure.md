# Infrastructure — gehen

> ⚠️ **SANITIZED — aucun secret ici.** Ce fichier part dans le zip remis à un externe.
> Ce projet n'a de toute façon **aucun secret** (pas de serveur, pas d'API, pas de compte).

## Stack technique
- **Langage / framework :** HTML + CSS + JavaScript vanilla, un seul fichier (`index.html`). Zéro dépendance, zéro build.
- **i18n :** DE / FR / EN, détection navigateur + switch de langue (défaut DE si le navigateur n'est ni de/fr/en). Choix persisté dans `localStorage`.
- **Base de données :** aucune — état persisté via `localStorage` du navigateur (clé `gehen-v1`, inclut `lang`).
- **Dépendances externes / services :** aucune (Cloudflare Pages sert un fichier statique, pas de runtime).

## Où ça tourne
| Environnement | Hébergeur / serveur | URL | Notes |
|---------------|---------------------|-----|-------|
| Prod          | Cloudflare Pages (compte Info@webdev4u.info) | `https://gehen.pages.dev` | Hébergement statique gratuit ; projet Pages `gehen`, branche prod `main` |
| Prod (legacy) | navigateur de Marcel | `file://` + `Heure de départ.app` | Toujours ouvrable en local ; le même fichier tourne des deux côtés |
| Source        | Mac mini (macmini-claude) | `~/_Business/_Projects/gehen/repo/index.html` | Source de vérité du code |

> ⚠️ `localStorage` est **par origine** : l'état sauvegardé en `file://` ne suit pas vers `pages.dev` (et inversement). Sans impact réel — les défauts sont identiques.

## Déploiement
Cloudflare Pages, deploy manuel depuis le Mac mini :
```sh
export CLOUDFLARE_API_TOKEN=…            # token webdev4u, scope Pages:Edit — coffre ~/.SuperUser/creds
export CLOUDFLARE_ACCOUNT_ID=…          # compte webdev4u — id dans le coffre ~/.SuperUser
D=$(mktemp -d); cp index.html "$D/"; npx --yes wrangler pages deploy "$D" --project-name gehen --branch main; rm -rf "$D"
```
Le `.app` local reste utilisable ; pour le mettre à jour, remplacer `index.html` (déjà fait au même endroit). Une nouvelle version = bump du commentaire de version + redeploy.

## DNS / domaines
Sous-domaine gratuit `gehen.pages.dev` (géré par Cloudflare Pages, aucun DNS à câbler). Option future : rattacher un sous-domaine custom sur `webdev4u.info` (zone Cloudflare, via Daria) → CNAME vers le projet Pages.

## CI / tests
Aucune CI. Test = ouvrir `index.html`, saisir une arrivée + un temps de travail, vérifier le calcul de départ.

## Sauvegardes / restauration
Le code vit dans `repo/` (git local sur le Mac mini) + Time Machine du Mac mini. Aucune donnée runtime à sauvegarder (localStorage côté navigateur de Marcel, jetable).
