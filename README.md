# Classification croisée du microbiote des feuilles de chêne

**Hao XIAO — M2 Mathématiques et Intelligence Artificielle, Université Paris-Saclay**  
Apprentissage non supervisé avancé · 2026–2027

## Objectif

Reproduction et analyse critique de la section 3.3 et de la figure 5 de l’article d’Aubert, Schbath et Robin (2021), à partir des 116 feuilles du jeu de données `oaks`. Le rapport étudie la classification croisée des comptages microbiens, l’interprétation des groupes, la sensibilité de l’ajustement et la sélection du nombre de groupes.

## Rapport

- [Rapport R Markdown : coclustering_Oaks_FR.Rmd](coclustering_Oaks_FR.Rmd)

## Reproduction

Dans R ou RStudio, installer les dépendances :

```r
install.packages(c("PLNmodels", "ggplot2", "cobiclust", "cluster",
                   "scales", "rmarkdown", "knitr"))
```

Depuis la racine du dépôt, avec Pandoc disponible (inclus dans RStudio), compiler le rapport en HTML :

```r
rmarkdown::render("coclustering_Oaks_FR.Rmd")
```

Les données sont fournies par `PLNmodels`. Le rapport produit les tableaux et graphiques à l’exécution. La première exploration de la grille peut prendre plusieurs dizaines de minutes. Les résultats de référence cités dans le texte correspondent à `cobiclust` 0.1.2 ; les versions effectivement utilisées sont indiquées dans le rapport.

## Référence

Aubert, J., Schbath, S. et Robin, S. (2021). *Model-based biclustering for overdispersed count data with application in microbial ecology*. Methods in Ecology and Evolution, 12, 1050–1061. [DOI](https://doi.org/10.1111/2041-210X.13582).
