# Exercice 2 : Bibliothèque

**Objectif** : modéliser une bibliothèque avec des documents génériques (`Document`) et des spécialisations (`Livre`, `Magazine`).

## Diagramme UML

```
          +--------------------+
          |     Document       |
          +--------------------+
          | - titre            |
          | - annee            |
          +--------------------+
          | + afficher()       |
          +--------------------+
                    ^
        +-----------+-----------+
        |                       |
+----------------+     +------------------+
|     Livre      |     |     Magazine     |
+----------------+     +------------------+
| - auteur       |     | - numero         |
| + afficher()   |     | + afficher()     |
+----------------+     +------------------+
```

## Exécution

```bash
python bibliotheque.py
```

## Résultat attendu

```
Livre: 1984 par George Orwell (1949)
Magazine: Science & Vie No. 456 (2023)
Livre: Le Petit Prince par Antoine de Saint-Exupéry (1943)
```

## Pistes d'extension

- Ajouter une méthode `est_recent()` dans `Document`.
- Ajouter une classe `Bibliotheque` avec une méthode `rechercher(titre)`.
- Version sérialisable avec `json`.
