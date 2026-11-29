# Plan de calibration

Cible : la serie de **telechargements cumulatifs** de Klavye Kreyol (a etendre jusqu'a la
date du jour, voir AUDIT.md point 0). Le modele doit reproduire la courbe, puis on l'exploite
pour la prevision a 90 jours / les scenarios.

---

## 1. Definir la cible (target function)

- Serie observee : `cumulative-downloads` en fonction du `jour`.
- Points `fiable = 0` (100/500/1000/3000) = paliers arrondis Play Console -> **fortement
  sous-pondere** ou ignores dans la fonction de cout. On ne calibre que sur `fiable = 1`.
- Tracer aussi l'**incidence** (derivative) : c'est elle qui porte le burst, donc c'est la
  que la calibration est informative.

## 2. Parametres libres vs fixes

| Parametre | Role | A calibrer ? |
|---|---|---|
| `population` | marche adressable | non -> valeur externe (marche) |
| `initial-users` | amorcage | oui |
| `initial-communities` | ou ca demarre | oui (entier) |
| `number-of-communities` | structure sociale | oui |
| `social-pressure` | force du bouche-a-oreille | oui |
| external-exposure (a creer) | choc media du burst | oui (amplitude + fenetre) |
| `uninstall-pressure` | churn | non identifiable seul -> fixer a 0 ou via peripheriques actifs |
| `days-per-tick` (a creer) | echelle de temps | oui (1 ou 0.5) |

## 3. Fonction de cout

Moindres carres ponderes sur l'incidence et le cumul, en echelle log (les valeurs vont de 100
a 3000+), sur les jours `fiable = 1` + la zone du burst :

```
cost = sum_j w_j * ( log(1 + sim_incidence_j) - log(1 + obs_incidence_j) )^2
```

Repetitions obligatoires : le modele est stochastique -> **10-30 replicats** par jeu de
parametres, on compare la **medianne** des replicats a l'observation, et on rapporte l'ecart
inter-replicats (incertitude du modele).

## 4. Methode d'optimisation

- ComportementSearch (ou grille + descente) sur 5-6 parametres.
- Phase 1 : population reduite (5-10k) pour explorer vite.
- Phase 2 : population reelle pour valider.

## 5. Validation (indispensable avant toute prevision)

- **Split temporel** : calibrer sur j0->j31, prevoir j32->j44, comparer. Si le modele ne
  prevoit pas deja le futur proche observe, il ne prevoira pas 90 jours.
- **Check de coherence** : le modele doit reproduire le plateau (saturation), pas seulement
  la montee.
- Rapport d'incertitude : bande de prediction (min/max sur replicats), pas un trait unique.

## 6. Prevision a 90 jours

- Lancer le modele calibre jusqu'a jour 139 + 90, moyenner sur N replicats, donner la bande.
- **Reference obligatoire** : comparer a une prevision naive (incidence recente constante)
  et a un modele de serie temporelle (Holt / Bass pur). Si l'ABM ne bat pas la prevision
  naive, le resultat honnete est : "le bouche-a-oreille ne predict rien de plus que la
  tendance", et il faut le dire plutot que de vendre une courbe.

## 7. Limites a declarer dans tout livrable

- 7 points observes (a 20+ attendus apres re-import) = tres peu pour calibrer 6 parametres.
- `uninstall-pressure` non identifie.
- Le burst est un evenement exogene : sa reproduction n'est PAS une validation du modele
  (il est injecte a la main), seule la queue de courbe valide la dynamique sociale.
