# Météorologie et surface brûlée des incendies

La météo du jour permet-elle de prévoir la taille d'un incendie ?

Dans ce projet, nous analysons sous R 517 feux survenus entre 2000 et 2003 dans le parc naturel de Montesinho, au Portugal.

## Résultats

- 68,9 % des feux ont lieu en août et septembre.
- La moitié des feux brûlent moins de 0,52 ha, mais le plus grand atteint 1090,84 ha.
- La température, l'humidité, le vent et la pluie ne diffèrent pas de façon détectable entre les petits feux et ceux de plus de 1 ha.
- Nos modèles ne font pas mieux que le hasard (AUC médiane de 0,50).

**Conclusion :** avec ces données, la météo du jour ne permet pas de prévoir la taille d'un feu déjà déclaré.

## Méthodes

- Analyse en composantes principales (ACP) et classification de Ward
- Tests du χ² et de Wilcoxon
- Régressions logistique et linéaire
- Validation sur 200 découpages aléatoires

## Données

[Forest Fires, UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/162/forest+fires) (Cortez et Morais, 2007)

## Autrices

Lucie Goncalves, Anna Ausseil et Cléo Quarez

M1 Mathématiques et applications, ingénierie mathématique pour l'environnement, Université d'Avignon, décembre 2026
