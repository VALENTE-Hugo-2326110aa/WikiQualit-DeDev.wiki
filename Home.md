# Les Décorateurs et le Singleton en Java

## Les Décorateurs

### Introduction

Le modèle de conception **Décorateur** est une solution structurelle destinée à enrichir dynamiquement les fonctionnalités d’un objet, tout en minimisant les modifications du code existant. Ce modèle repose sur une approche modulaire et flexible qui utilise la **composition** plutôt que l'**héritage**.

---
### Pourquoi est-ce important ?

Dans les systèmes logiciels, les exigences évoluent constamment. Ajouter des fonctionnalités sans casser le code existant est un défi majeur pour les développeurs. Le modèle Décorateur répond à ce besoin en permettant :

- **L'extensibilité** : Ajouter ou modifier des comportements sans toucher à la structure de base.
- **La modularité** : Combiner des fonctionnalités sans créer une explosion de sous-classes.

---

#### Exemple du quotidien

Pensez à une pizza. Vous commencez avec une base simple (margarita), puis vous ajoutez des ingrédients comme :

- Du fromage
- Des champignons
- Du jambon

Chaque ajout enrichit la pizza sans modifier la base. Le modèle Décorateur suit le même principe pour les objets en programmation.


---
---

``
## Le Singleton 


