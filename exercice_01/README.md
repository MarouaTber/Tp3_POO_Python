# Exercice 1 : Gestion des employés

**Objectif** : mettre en œuvre l'héritage pour distinguer une classe de base (`Employe`) et ses spécialisations (`Manager`, `Developpeur`).

## Diagramme UML

```
        +--------------------+
        |      Employe       |
        +--------------------+
        | - nom              |
        | - salaire_base     |
        +--------------------+
        | + salaire_total()  |
        | + __str__()        |
        +--------------------+
                 ^
      +----------+-----------+
      |                      |
+--------------+   +------------------+
|   Manager    |   |   Developpeur    |
+--------------+   +------------------+
| - prime      |   | - technologie    |
| + salaire_   |   | + salaire_total()|
|   total()    |   +------------------+
+--------------+
```

## Exécution

```bash
python employes.py
```

## Résultat attendu

```
Alice gagne 2000 €
Bob gagne 3300 €
Charlie gagne 2700 €
```

## Points d'apprentissage

- Utilisation de `super()` pour hériter des constructeurs.
- Redéfinition de méthode (`salaire_total`).
- Représentation propre via `__str__`.
