# Les Décorateurs et le Singleton en Java

## Les Décorateurs

---

### Introduction

Le modèle de conception **Décorateur** est une solution structurelle destinée à enrichir dynamiquement les fonctionnalités d’un objet en minimisant les modifications du code existant. Ce modèle repose sur une approche modulaire et flexible qui utilise la **composition** plutôt que l'**héritage**.

#### Pourquoi c'est important ?

Dans les systèmes logiciels, les exigences évoluent constamment. Ajouter des fonctionnalités sans casser le code existant est un défi majeur pour les développeurs. Le modèle Décorateur répond à ce besoin en permettant :

1. **L'extensibilité :** Ajouter ou modifier des comportements sans toucher à la structure de base.
2. **La modularité :** Combiner des fonctionnalités sans créer une explosion de sous-classes.

**Exemple du quotidien :** Pensez à une pizza. Vous commencez avec une base simple (margarita), puis vous ajoutez des ingrédients comme du fromage, des champignons, ou du jambon. Chaque ajout enrichit la pizza sans modifier la base. Le modèle Décorateur suit le même principe pour les objets en programmation.

---

### Problème à résoudre

#### Limite de l’héritage

L’héritage est souvent utilisé pour étendre les fonctionnalités d’une classe. Cependant, cela entraine une explosion de sous-classes lorsqu'il faut gérer de nombreuses combinaisons possibles de fonctionnalités soit $2^{\text{nombre d'options}}$.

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
   - Exemple : Une classe `Cafe` qui fournit la description et le coût d’une boisson de base.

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
| Composant        |<---------------+
| + operation()    |                |
+------------------+                |
          ^                         |
          |                         |
+------------------+        +---------------------+
| ConposantConcret |        | Decorateur          |
| + operation()    |        | + operation()       |
+------------------+        +---------------------+
                                    ^
                                    |
                      +---------------------+
                      | DecorateurConcretA  |
                      | + operation()       |
                      +---------------------+
```

---

### Exemple en Java

Voici un exemple concret mettant en œuvre un système de gestion de boissons avec des décorateurs.

#### 1. Interface de base

L'interface `Boisson` définit les méthodes que toutes les boissons doivent implémenter.

```java
public interface Boisson {
    // Retourne la description de la boisson
    String getDescription();

    // Retourne le coût de la boisson
    double getCout();
}

```

#### 2. Composant concret

La classe `Cafe` représente une boisson simple sans aucune option.

```java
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
- La classe `Cafe` implémente l'interface `Boisson`.
- Elle fournit une description simple ("Café") et un coût fixe (2.0€).

#### 3. Classe Décorateur abstraite

La classe 'BoissonDecorateur' encapsule un objet 'Boisson' et redéfinit ses méthodes.

```java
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
- `BoissonDecorateur` agit comme une couche intermédiaire.
- Elle délègue les appels à l'objet qu'elle encapsule, permettant d'ajouter des comportements sans altérer l'objet de base.

#### 4. Décorateurs concrets

##### Ajout de sucre :
```java
public class Sucre extends BoissonDecorateur {
    public Sucre(Boisson boisson) {
        super(boisson);
    }

    @Override
    public String getDescription() {
        return boisson.getDescription() + ", Sucre"; // Ajout de "Sucre"
    }

    @Override
    public double getCout() {
        return boisson.getCout() + 0.2; // Ajout de 0.2€ au coût
    }
}

```

##### Ajout de lait :
```java
public class Lait extends BoissonDecorateur {
    public Lait(Boisson boisson) {
        super(boisson);
    }

    @Override
    public String getDescription() {
        return boisson.getDescription() + ", Lait"; // Ajout de "Lait"
    }

    @Override
    public double getCout() {
        return boisson.getCout() + 0.5; // Ajout de 0.5€ au coût
    }
}

```

#### 5. Utilisation
Voici un exemple de création d’un café personnalisé avec plusieurs options :
```java
public class Main {
    public static void main(String[] args) {
        // Création d'un café simple
        Boisson cafe = new Cafe();

        // Ajout de sucre
        cafe = new Sucre(cafe);

        // Ajout de lait
        cafe = new Lait(cafe);

        // Affichage final
        System.out.println(cafe.getDescription() + " coûte " + cafe.getCout() + "€");
    }
}

```

##### Résultat attendu :
```
Café, Sucre, Lait coûte 2.7€
```


---

### Avantages et Limites

#### Avantages

- **Flexibilité accrue :** Ajoute des fonctionnalités à la volée, sans modifier les classes existantes.

- **Réduction de la complexité :** Évite la création de multiples sous-classes pour chaque variation.

- **Respect du principe d’ouverture/fermeture :** Permet d’ajouter des comportements sans modifier le code existant.

- **Réutilisabilité :** Les décorateurs peuvent être combinés ou appliqués à différents objets.


#### Limites

- **Complexité accrue :** Une chaîne de décorateurs peut rendre le suivi du comportement final difficile.

- **Surcharge d’objets :** Chaque décorateur ajoute un niveau supplémentaire d’enveloppement, ce qui peut affecter les performances dans les systèmes critiques.

- **Erreurs de configuration :** Une mauvaise combinaison de décorateurs peut entraîner des comportements inattendus.


---

### Applications pratiques

#### Exemple d’entreprise : Netflix

Netflix utilise une implémentation du modèle Décorateur dans ses systèmes de streaming pour enrichir dynamiquement les fonctionnalités des flux vidéo.

##### Contexte

Lorsqu’un utilisateur regarde une vidéo sur Netflix, plusieurs couches de fonctionnalités sont appliquées dynamiquement au flux vidéo :

1. **Chiffrement :** La vidéo est encryptée pour sécuriser le transfert.
2. **Compression :** Le flux vidéo est compressé pour réduire la bande passante.
3. **Adaptation au réseau :** La résolution de la vidéo est ajustée dynamiquement en fonction de la qualité de la connexion.

##### Illustration UML pour Netflix
```
+------------------+
| VideoStream      |<----------------+
| + play()         |                |
+------------------+                |
          ^                         |
          |                         |
+------------------+        +---------------------+
| StreamDeBase     |        | DecorateurStream    |
| + play()         |        | + play()            |
+------------------+        +---------------------+
                                    ^
                                    |
                      +---------------------------+
                      | DecorateurCompression     |
                      | + play()                  |
                      +---------------------------+
                                    ^
                                    |
                      +---------------------------+
                      | DecorateurCryptage        |
                      | + play()                  |
                      +---------------------------+

```

##### Implémentation

Ces fonctionnalités sont ajoutées dynamiquement au flux vidéo en suivant le modèle Décorateur :

- Le **flux vidéo de base** est le composant de départ.
- Chaque fonctionnalité (chiffrement, compression, adaptation) est encapsulée dans un décorateur.
- Ces décorateurs peuvent être empilés dans n’importe quel ordre en fonction des besoins de l’utilisateur ou des conditions réseau.

##### Avantages pour Netflix

- **Flexibilité :** Permet de moduler les fonctionnalités selon les utilisateurs et les conditions réseau.
- **Évolutivité :** Les possibles nouvelles fonctionnalités peuvent être ajoutées sans modifier le flux de base.

##### Illustration simplifiée en pseudo-code

```
Stream VideoStream = new StreamDeBase();       // Flux vidéo de base
VideoStream = new DecorateurCryptage(videoStream);  // Ajout du chiffrement
VideoStream = new DecorateurCompression(videoStream); // Ajout de la compression
videoStream = new NetworkAdaptationDecorator(videoStream); // Adaptation réseau

videoStream.play(); // Le flux final combine toutes les fonctionnalités

```

---


### Conclusion

Le modèle Décorateur est une solution incontournable dans le développement d'applications modernes nécessitant des objets modulables et extensibles.  
Il se distingue par son **approche dynamique**, qui enrichit les fonctionnalités d’un objet sans affecter directement sa structure de base. En favorisant la **composition** sur l'**héritage**, il résout des problèmes critiques tels que l'explosion des sous-classes et le couplage rigide.

Grâce à ses nombreux avantages, il trouve des applications dans des domaines variés, des systèmes de streaming (Netflix) aux API en Java. Toutefois, comme tout modèle, son utilisation nécessite une compréhension claire des besoins et un équilibre pour éviter une complexité excessive.

#### En résumé, le modèle Décorateur :

- Renforce la **modularité** et la **maintenabilité** du code.
- Offre une grande **flexibilité** pour répondre aux exigences changeantes des projets logiciels.
- Constitue un **outil puissant**, essentiel pour tout développeur cherchant à créer des systèmes robustes et évolutifs.


---

### Références et ressources

- [Design Patterns: Elements of Reusable Object-Oriented Software](https://en.wikipedia.org/wiki/Design_Patterns)
- [Java API Documentation (java.io)](https://docs.oracle.com/javase/8/docs/api/java/io/package-summary.html)
- Netflix Tech Blog : [https://netflixtechblog.com/](https://netflixtechblog.com/)
- Tutoriels sur le modèle Décorateur :
  - [Baeldung - Java Decorator Pattern](https://www.baeldung.com/java-decorator-pattern)
  - [GeeksforGeeks - Decorator Pattern](https://www.geeksforgeeks.org/decorator-pattern/)
- Vidéo explicative : [Design Patterns en Java - Décorateur (YouTube)](https://www.youtube.com/results?search_query=decorator+pattern+java)



---
---


## Le Singleton 

### Résumé :
Le singleton permet d'avoir une unique instance d'un objet en restreignant l'instanciation de celui-ci et en renvoyant une unique instance.

---

### Définition :
le singleton est un [patron de conception](https://fr.wikipedia.org/wiki/Patron_de_conception) (design pattern), appartenant à la catégorie des patrons de création, dont l'objectif est de restreindre l'instanciation d'une classe à un seul objet. On fournira alors un accès global à celui-ci. Il s'agit d'un des patrons de création les plus simples mais les plus couramment utilisés.
<sub><sup>*Wikipédia*</sup></sub>

---

### Utilité :
Le pattern Singleton est essentiel pour plusieurs raisons. Voici en détail à quoi il sert et les problèmes qu'il résout :

#### 1. Utilisation Principale
- **Accès Contrôlé à une Ressource Unique** : Le Singleton permet de s'assurer qu'une seule instance d'une classe est créée et fournit un point d'accès global à cette instance. Cela est particulièrement utile pour des ressources partagées comme des connexions de base de données, des fichiers de configuration ou des objets de journalisation.

#### 2. Problèmes Résolus :
- **Gestion des Ressources** : Empêche la création d'instances multiples d'une classe, ce qui est crucial pour les ressources coûteuses en mémoire ou en traitement.
- **Consistance de l'État** : Garantit qu'une seule instance est utilisée, ce qui maintient l'état de l'application cohérent.
- **Synchronisation et Thread-Safety** : En environnement multi-thread, le Singleton peut contrôler l'accès concurrent à la ressource, évitant ainsi les conflits et les incohérences.

### Avantage et Désavantage :

#### Avantage :
- **Simplicité et Facilité d'Accès** : Permet d'avoir un point d'acces commun de manière simple.
- **Réduction du Coût en Ressource** : Avoir une seule instance de l'objet permet de ne pas surcharger la mémoire et donc d'économiser des ressources.
- **Maintenabilité** : Facilite la gestion et le contrôle de l'accès à la ressource partagée.

#### Désavantage :
- **Difficile à tester** : Le principe même du Singleton rend les tests plutôt difficile puisqu'il n'éxiste qu'une seule instance qui peut être partagé entre plusieur test. Cela peut nuire à l'isolation des tests et rendre le processus de test plus compliqué.

**Exemple de Code (Java) :**
Création de la classe *DatabaseConnection*
```java
public class DatabaseConnection {
    private static DatabaseConnection instance;

    // Constructeur privé pour empêcher l'instanciation directe
    private DatabaseConnection() {
        // Code pour initialiser la connexion à la base de données
    }

    // Méthode pour récupérer l'instance unique
    public static DatabaseConnection getInstance() {
        if (instance == null) {
            instance = new DatabaseConnection();
        }
        return instance;
    }

    public void connect() {
        System.out.println("Connexion à la base de données.");
    }

    public void disconnect() {
        System.out.println("Déconnexion de la base de données.");
    }
}
```
Problème du test
```java
public class DatabaseConnectionTest {

    @Test
    public void testConnection() {
        DatabaseConnection db1 = DatabaseConnection.getInstance();
        db1.connect();

        // Test de la déconnexion
        DatabaseConnection db2 = DatabaseConnection.getInstance();
        db2.disconnect();

        // Problème : db1 et db2 font référence à la même instance
        // Ce test peut devenir non déterministe si les méthodes changent l'état global
    }
}
```

### Exemple d'utilisation :
- **Connexion à la Base de Données** : Assure qu'il n'y a qu'une seule connexion active, évitant ainsi des conflits ou la surcharge de la base de données.
- **Service de Journalisation** : Centralise la gestion des logs, évitant la duplication d'informations et assurant un enregistrement cohérent des événements.

### Implémentation :

#### Principe en Algorithmie :

```
Classe Singleton:
    // Variable privée pour stocker l'instance unique
    Privée static instance

    // Constructeur privé pour empêcher l'instanciation externe
    Privé Constructor():
        Si instance existe déjà:
            // Si l'instance existe, lève une exception ou fait rien
        Sinon:
            // Initialise l'instance unique

    // Méthode publique pour accéder à l'instance unique
    Public static obtenirInstance():
        Si instance est null:
            Créer une nouvelle instance de la classe
        Retourner l'instance

    // Autres méthodes de la classe
    Méthode exempleMéthode():
        // Logiciel ou fonctionalité de la classe
```

##### En Java :

```java
public final class Singleton {
    private static Singleton instance;

    private Singleton() {
      // Le constructeur doit être en private pour ne pas pouvoir être instancié ailleurs.
    }

    public static Singleton getInstance(String value) {
        if (instance == null) {
            instance = new Singleton(value);
        }
        return instance;
    }
}
```

### Conclusion :

Le Singleton est un patron de conception (design pattern) qui garantit qu'une classe ne possède qu'une seule instance dans le programme, et fournit un point d'accès global à cette instance. L'objectif principal du Singleton est de contrôler l'accès à une ressource partagée (comme une connexion à une base de données, un gestionnaire de configuration, ou un journal de logs) et de s'assurer qu'il n'y a pas de création multiple d'instances de cette ressource.

