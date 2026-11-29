# Audit du modele `KlavyeKreyol.nlogox`

Audit realise le 2026-11-28, avant toute calibration. Chaque point a ete verifie dans le
code ou dans les donnees. Classes par gravite.

Objectif du projet (valide par Medhi) : **prevoir les telechargements a 90 jours** de
l'application "Klavye Kreyol Karukera", en calibrant le modele ABM sur la serie observee.

---

## 0. BLOQUANT N-1 - La serie observee est perimee de 95 jours

- Dernier point du CSV : `2026-08-25` = **jour 44** de campagne (debut 2026-07-12).
- Nous sommes le **2026-11-28** = **jour 139**.
- Il manque donc **95 jours** d'observations.

Prevoir 90 jours a partir d'une courbe arretee 95 jours en arriere n'a pas de sens : le
modele calibrerait une dynamique de juillet-aout et la projetterait en decembre-mars, en
ignorant tout ce qui s'est passe depuis (nouveau burst, decline, mise en avant Play, autre
store, etc.).

**ACTION PREALABLE OBLIGATOIRE** : re-importer `docs/stats/downloads.json` (repo
`KreyolKeyb`, absent de cette machine) ou exporter la Play Console jusqu'a la date du jour,
et etendre `data/adoption_observee.csv`. Sans cela, la prevision a 90 jours est impossible.

---

## 1. BLOQUANT N0 - Un ABM pair-a-pair ne produit pas la forme de la courbe observee

Incidence quotidienne calculee depuis les cumuls :

| Segment | Incidence | Commentaire |
|---|---|---|
| j0 -> j21 | ~19 / j | demarrage lent |
| **j22 -> j31** | **~222 / j** | **burst, x11** |
| j32 -> j44 | ~15-25 / j | effondrement, /10 |

Signature : un **choc exogene** (post, article, influenceur, mise en avant) suivi d'une
**saturation rapide**. Un modele purement pair-a-pair comme celui-ci genere une sigmoide
progressive, jamais un pic suivi d'un plateau.

**CONSEQUENCE** : sans variable d'exposition externe, aucune calibration ne marchera. Il
faut ajouter une composante d'adoption independante du voisinage (`external-exposure`,
impulsion sur une fenetre de jours).

> Note d'expert, a trancher : pour une **prevision chiffrée** a 90 jours, une methode de
> serie temporelle - ou meme la persistance de l'incidence recente - battra cet ABM.
> L'ABM se justifie pour des **scenarios** (effet d'un nouveau burst, de ponts
> supplementaires, de la retention). Prevoir un modele de reference en serie temporelle.

---

## 2. Sliders FANTOMES (jamais lus par le code)

- `social-threshold` (present dans l'interface, defaut 8)
- `uninstall-threshold` (present dans l'interface, defaut 1)

Aucune occurrence de ces deux variables dans le code : les probabilites sont codees en dur
dans `installation-probability` et `uninstall-probability`. Ces reglages sont **morts** et ne
peuvent pas servir de parametres de calibration.

**DECISION** : soit les supprimer de l'interface, soit les cableler reellement.

---

## 3. `total-installations` n'est pas un cumul

Dans `go`, `total-installations` est reassigne a `count turtles with [installed?]` : c'est le
**stock courant**, pas le cumul. `total-uninstallations`, lui, est bien cumulatif. Les deux
sont traces sur le meme graphique -> incoherent, et **aucun des deux ne correspond a une
serie de telechargements cumul** (qui ne redescend jamais).

**ACTION** : ajouter un drapeau `ever-installed?` par tortue et un compteur
`cumulative-downloads` qui ne fait que croitre. C'est LA serie a comparer au CSV.

---

## 4. Churn dans le meme tick (artefact d'ordre d'evaluation)

Le bloc desinstallations (`ask turtles with [installed?]`) s'execute **apres** le bloc
installations. Une tortue installee au tick courant peut donc se retrouver desinstallable du
meme tick, avec `installed-neighbors` potentiellement = 0, donc a la probabilite maximale
`uninstall-pressure / 100`. C'est un artefact d'evaluation, pas de la dynamique.

**ACTION** : mise a jour en deux temps -> calculer et figer toutes les decisions, puis les
appliquer.

---

## 5. Granularite temporelle manquante

Rien ne definit la duree d'un tick en **jours**. Sans `days-per-tick`, impossible d'aligner
les jours d'observation sur la simulation.

**ACTION** : introduire `days-per-tick` et tracer en jours, pas en ticks.

---

## 6. `population` doit etre la taille du marche, pas un reglage

A 100 000 arbitraires, le taux d'adoption n'a pas de denominateur realiste et les ~3356
telechargements ne se rattachent a rien. `population` doit egaler le **marche adressable**
(Guadeloupe / cible diaspora), sinon % d'adoption et saturation n'ont aucun sens.

---

## 7. `create-local-network` - logique de degre morte

`desired-local-links - count link-neighbors` : au moment de l'appel, aucun lien n'existe
encore (les ponts sont crees apres), donc `count link-neighbors` = 0 et la soustraction ne
sert a rien. Le degre effectif est toujours `desired-local-links`.

---

## 8. `uninstall-pressure` non identifiable depuis les seuls cumulatifs

Les desinstallations ne sont **pas observables** dans le CSV (telechargements bruts).

**ACTION** : exporter les "peripheriques actifs" (Play Console) pour contraindre la
retention, sinon figer `uninstall-pressure` a 0 et l'assumer comme limite du modele.

---

## 9. Environnement / performance

- NetLogo **non installe** (`which netlogo` vide). Calibration headless impossible en l'etat.
  Prevoir NetLogo 7 en mode `--headless`, ou pyNetLogo / BehaviorSearch.
- 100k tortues sur un monde 201x201 avec `in-radius` par agent au setup -> setup tres lent,
  genant pour une recherche de parametres (des centaines de run). Explorer a 5-10k, valider
  a la taille reelle.

---

## Ordre de correction propose

1. Re-importer les donnees jusqu'a aujourd'hui (bloquant N-1).
2. Supprimer ou cableler les sliders fantomes.
3. Ajouter `ever-installed?` + `cumulative-downloads` (la serie cible).
4. Corriger le churn intra-tick (deux temps).
5. Ajouter `days-per-tick` et tracer en jours.
6. Ajouter `external-exposure` (choc exogene) - indispensable pour la forme de la courbe.
7. Recalibrer `population` = marche adressable.
8. Installer NetLogo headless et lancer la calibration (voir `PLAN_CALIBRATION.md`).

---

## Validation du 29/11/2026 (NetLogo 7.0.4 headless)

Corrections appliquees au modele puis verifiees par execution reelle (`netlogo-headless.sh`,
experience BehaviorSpace embarquee, 3 replicats x 60 jours, population 2000 / marche 100 000) :

- Sliders fantomes supprimes, remplaces par `days-per-tick`, `market-size`,
  `external-pulse-strength`, `media-pulse-start`, `media-pulse-end`.
- Serie cible ajoutee : `ever-installed?` + `cumulative-downloads` (un telechargement
  par agent, comme Google Play) + `downloads-scaled` (mise a l'echelle du marche).
- `go` reecrit en deux temps, puis corrige : `ask` ne doit JAMAIS recevoir une liste
  d'agents (`lput self`) - c'est un no-op silencieux qui gelait la simulation.
  Les decisions sont des agentsets (`turtles with [ ... ]`).
- Choc exogene media implemente (voie externe independante du bouche-a-oreille),
  indispensable pour reproduire le burst j22-j31.
- Chargement du CSV via `../data/adoption_observee.csv` (repli memoire 7 points si absent).
- Plot de comparaison simulation/observation + monitors jours/telechargements ;
  ancien plot "Taux d'adoption" (code invalide) supprime.

Resultat (reglages par defaut, non calibres) : la signature de la courbe observee est
reproduite - incidence ~2/j avant j22, 15 a 24/j pendant la fenetre media (j22-j31),
puis ~6/j. `data-loaded?` = true sur les 3 replicats.

Reste bloquant pour la prevision a 90 jours : les donnees Play Console s'arretent au
jour 44 de campagne (25 aout) alors que nous sommes au jour 139. Sans re-export,
la calibration ne peut contraindre que 44 jours et la prevision reste un extrapolation.
