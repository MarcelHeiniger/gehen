# 0002 — Switch format temps de travail + plage de pause

**Date :** 2026-07-16
**Statut :** accepté

## Contexte
1. Marcel a constaté qu'il travaille en réalité **5:36 (5 h 36 en h:mm)**, pas 5,36 décimal. L'auto-détection précédente (présence de « : » = h:mm, sinon décimal) rendait « 5,36 » toujours décimal → mauvaise interprétation.
2. Il voulait pouvoir saisir la pause comme une **plage horaire (de → à)** en plus de la box « minutes ».

## Décision
1. **Switch explicite h:mm ⇄ décimal** (contrôle segmenté). Défaut = **h:mm « 5:36 »**. Le switch **convertit** la valeur affichée en préservant la durée réelle (5:36 ⇄ 5,6). En mode h:mm, les séparateurs `:`, `,`, `.` sont tous acceptés comme h/mm ; en mode décimal, `,`/`.` sont la partie décimale.
2. **Plage de pause « de → à »** inline (deux champs `type=time`) sous la box minutes. Quand les deux heures sont renseignées, la durée est calculée et **pilote** la box minutes (mise en lecture seule). Un bouton `×` efface la plage et rend la box éditable.

## Pourquoi
- Un switch lève l'ambiguïté une fois pour toutes plutôt que de deviner selon la ponctuation.
- Conversion à durée constante = comportement attendu d'un sélecteur d'unité (comme km/miles).
- Plage inline (pas de modal) = zéro clic supplémentaire pour un si petit outil ; toujours visible. (Marcel avait évoqué un modal « ev » — inline retenu pour la simplicité ; réversible si besoin.)
- La box minutes reste la **source de vérité unique** utilisée par le calcul ; la plage n'est qu'un moyen de la remplir → pas de double état contradictoire.

## Conséquences
- Clé `localStorage` bumpée `v2 → v3` (nouveau schéma : `mode`, `pFrom`, `pTo`). L'ancien état v2 de Marcel est écarté → il retombe sur le défaut h:mm « 5:36 », ce qui correspond exactement à son besoin.
- Une plage `à` antérieure à `de` est traitée comme chevauchant minuit (`+1440`), cas improbable pour une pause mais géré sans erreur.
