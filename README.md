# Feux de forêt au Québec, 1972-2025 : tableau de bord Power BI

Tableau de bord interactif sur l'historique des feux de forêt au Québec, construit dans Power BI Desktop à partir des données ouvertes du ministère des Ressources naturelles et des Forêts (MRNF).

**Aperçu rapide :** [tableau de bord en PDF](feux_quebec_tableau_de_bord.pdf) · fichier Power BI : [`feux_quebec.pbix`](feux_quebec.pbix) (à ouvrir avec Power BI Desktop, gratuit)

![Vue d'ensemble](captures/page1_vue_ensemble.png)

![Causes et saisons](captures/page2_causes_saisons.png)

![Grands feux et zones de protection](captures/page3_grands_feux.png)

## Questions

- Combien de feux et combien d'hectares brûlés chaque année depuis 1972 ? 2023 est-elle exceptionnelle ?
- Quelle part des feux et de la superficie brûlée vient de la foudre, et quelle part de causes humaines ?
- À quel moment de l'année les feux commencent-ils, selon leur cause ?
- Où se trouvent les grands feux, et quel est le poids de la zone nordique ?

## Données

| Donnée | Source | Licence |
|---|---|---|
| Points d'origine des feux de forêt, 1972-2025 (45 030 feux) | MRNF, [Feux de forêt](https://www.donneesquebec.ca/recherche/dataset/feux-de-foret), Données Québec | CC-BY 4.0 |

Champs utilisés (d'après le dictionnaire du MRNF) : année, zone de protection (`SECTION` : intensive ou nordique), cause (foudre ou humaine), dates de début, de rapport et d'extinction, superficie officielle (`SUP_HA`), latitude et longitude.

## Méthode

1. **Préparation (QGIS)** : export de la table d'attributs de la couche de points en CSV, sans géométrie.
2. **Nettoyage (Power Query)** : typage des colonnes (nombres lus avec le point décimal), lecture des dates `AAAA/MM/JJ`, date de référence = date de début, ou date de rapport si la date de début manque (moins de 1 % des feux), colonnes calculées (mois, décennie, durée en jours, classe de taille).
3. **Modèle** : table `Calendrier` en DAX, reliée aux feux par la date de référence (relation 1 à plusieurs).
4. **Mesures DAX** : nombre de feux, superficie, part des feux et de la superficie dues à la foudre (`CALCULATE` + `KEEPFILTERS`, pour rester juste quand on filtre par cause), superficie médiane, nombre de grands feux (200 ha et plus).
5. **Rapport** : trois pages avec des segments synchronisés (cause, période, zone).

## Résultats

- **45 030 feux et environ 18 M ha brûlés** de 1972 à 2025. **2023** dépasse 4 M ha, environ le double de 1989 et de 2013.
- **La foudre allume de 21 % à 37 % des feux** selon la décennie, mais cause **94 % de la superficie brûlée**.
- **Les feux d'origine humaine culminent en mai** (printemps), **ceux de foudre en juin et juillet**. Presque toute la superficie brûlée vient des feux de foudre qui commencent en juin et juillet.
- **1 712 grands feux (200 ha et plus)**, moins de 4 % des feux, font **99 % de la superficie brûlée** ; 1 504 sont des feux de foudre.
- **La zone nordique** compte beaucoup moins de feux que la zone intensive, mais la plus grande partie de la superficie brûlée.
- **6 des 10 plus grands feux datent de 2023** ; le plus grand (feu de foudre, zone nordique, début le 27 mai 2023) dépasse 1 million d'hectares.

## Limites

- La carte de la page 3 est un nuage de points (longitude, latitude) sans fond de carte : les visuels de carte de Power BI demandent une connexion à un compte de travail ou d'école.
- Elle n'affiche que les feux de 200 ha et plus, pour rester lisible.
- La date de début est parfois une estimation (dictionnaire du MRNF).
- Le nombre de feux enregistrés dépend aussi de la détection et de la protection selon les époques et les zones : les écarts entre décennies ne s'interprètent pas sans autre analyse.

## Structure du dépôt

```
feux_quebec.pbix                    rapport Power BI
feux_quebec_tableau_de_bord.pdf     export PDF des trois pages
captures/                           captures d'écran des pages
```

## Outils

QGIS, Power BI Desktop (Power Query, DAX), GitHub.

## Références

- MRNF. *Feux de forêt*. Données Québec. https://www.donneesquebec.ca/recherche/dataset/feux-de-foret
- Ressources naturelles Canada (2026). *Wildland fire causes and trends in Canada: national and regional perspectives*.
- Stocks, B. J. et al. (2002). Large forest fires in Canada, 1959–1997. *Journal of Geophysical Research*, 107, 8149.
- Microsoft. *KEEPFILTERS (DAX)*. https://learn.microsoft.com/dax/keepfilters-function-dax

## Auteur

Nourredine Anaroua Fodi, géomaticien. Projet personnel d'autoformation (2026), réalisé uniquement avec des données publiques.
