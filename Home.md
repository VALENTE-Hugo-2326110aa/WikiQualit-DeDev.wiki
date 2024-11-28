# Les Décorateurs et le Singleton en Java

## Wiki : Les Décorateurs en Java

---

### Introduction

Le modèle de conception **Décorateur** est une solution structurelle destinée à enrichir dynamiquement les fonctionnalités d’un objet, tout en minimisant les modifications du code existant. Ce modèle repose sur une approche modulaire et flexible qui utilise la **composition** plutôt que l'**héritage**.

#### Pourquoi est-ce important ?

Dans les systèmes logiciels, les exigences évoluent constamment. Ajouter des fonctionnalités sans casser le code existant est un défi majeur pour les développeurs. Le modèle Décorateur répond à ce besoin en permettant :

1. **L'extensibilité** : Ajouter ou modifier des comportements sans toucher à la structure de base.
2. **La modularité** : Combiner des fonctionnalités sans créer une explosion de sous-classes.

**Exemple du quotidien** : Pensez à une pizza. Vous commencez avec une base simple (margarita), puis vous ajoutez des ingrédients comme du fromage, des champignons, ou du jambon. Chaque ajout enrichit la pizza sans modifier la base. Le modèle Décorateur suit le même principe pour les objets en programmation.

---

### Problème à résoudre

#### Limitation de l’héritage

L’héritage est souvent utilisé pour étendre les fonctionnalités d’une classe. Cependant, cela peut entraîner une explosion de sous-classes lorsqu'il faut gérer de nombreuses combinaisons possibles de fonctionnalités.

#### Exemple

Dans une application de gestion de boissons :

- Une classe `Boisson` représente une boisson générique.
- Pour chaque option (lait, sucre), il faudrait créer une nouvelle sous-classe :
  - `CaféAvecSucre`
  - `CaféAvecLait`
  - `CaféAvecLaitEtSucre`

Si l’on ajoute une nouvelle option (par exemple "chocolat"), le nombre de sous-classes double, rendant le système rapidement ingérable.

#### Solution avec le modèle Décorateur

Plutôt que de créer une nouvelle sous-classe pour chaque combinaison, le modèle Décorateur permet d’ajouter les fonctionnalités de manière dynamique en enveloppant un objet avec des décorateurs.

#### Connaissances nécessaires pour résoudre ce problème

Pour appliquer le modèle Décorateur, il faut maîtriser les concepts suivants :

- **Les interfaces** et leur rôle dans la définition d’un contrat commun.
- **La composition** et la manière dont un objet peut "contenir" un autre objet pour enrichir son comportement.
- **Le polymorphisme**, qui permet de traiter un objet et ses extensions comme une seule entité.

---

### Concepts clés

Le modèle Décorateur repose sur quatre éléments principaux :

1. **Composant (Component)** :
   - Interface ou classe abstraite définissant les fonctionnalités de base.
   - Exemple : Une interface `Boisson` décrivant les méthodes `getDescription()` et `getCout()`.

2. **Composant concret (Concrete Component)** :
   - Une classe qui implémente le composant de base.
   - Exemple : Une classe `Café` qui fournit la description et le coût d’une boisson de base.

3. **Décorateur abstrait (Abstract Decorator)** :
   - Une classe abstraite qui étend le composant et contient une référence à un autre composant (qu'elle décore).
   - Exemple : Une classe `BoissonDecorateur` qui encapsule un objet de type `Boisson`.

4. **Décorateurs concrets (Concrete Decorators)** :
   - Des classes spécifiques qui ajoutent des fonctionnalités supplémentaires.
   - Exemple : Une classe `Sucre` ou `Lait` qui modifie la description et le coût d’une boisson.

---

### Illustration UML

```plaintext
+------------------+
| Component        |<---------------+
| + operation()    |                |
+------------------+                |
          ^                         |
          |                         |
+------------------+        +---------------------+
| ConcreteComponent|        | Decorator           |
| + operation()    |        | + operation()       |
+------------------+        +---------------------+
                                    ^
                                    |
                      +---------------------+
                      | ConcreteDecoratorA  |
                      | + operation()       |
                      +---------------------+
```

---

### Exemple en Java

Voici un exemple concret mettant en œuvre un système de gestion de boissons avec des décorateurs.

#### 1. Interface de base

L'interface 'Boisson' définit les méthodes que toutes les boissons doivent implémenter.

```
public interface Boisson {
    // Retourne la description de la boisson
    String getDescription();

    // Retourne le coût de la boisson
    double getCout();
}

```

#### 2. Composant concret

La classe 'Cafe' représente une boisson simple sans aucune option.

```
public class Cafe implements Boisson {

    @Override
    public String getDescription() {
        return "Café"; // Description de base
    }

    @Override
    public double getCout() {
        return 2.0; // Prix de base du café
    }
}

```

##### Explication :
- La classe 'Cafe' implémente l'interface 'Boisson'.
- Elle fournit une description simple ("Café") et un coût fixe (2.0€).

#### 3. Classe Décorateur abstraite

La classe 'BoissonDecorateur' encapsule un objet 'Boisson' et redéfinit ses méthodes.

```
public abstract class BoissonDecorateur implements Boisson {
    protected Boisson boisson;

    public BoissonDecorateur(Boisson boisson) {
        this.boisson = boisson;
    }

    @Override
    public String getDescription() {
        return boisson.getDescription(); // Délègue à la boisson encapsulée
    }

    @Override
    public double getCout() {
        return boisson.getCout(); // Délègue à la boisson encapsulée
    }
}

```

##### Explication :
- 'BoissonDecorateur' agit comme une couche intermédiaire.
- Elle délègue les appels à l'objet qu'elle encapsule, permettant d'ajouter des comportements sans altérer l'objet de base.




## Le Singleton 


