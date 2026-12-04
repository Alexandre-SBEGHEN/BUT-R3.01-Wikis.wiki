# Stratégie

## Présentation

La stratégie est un [**patron de conception**](https://github.com/Alexandre-SBEGHEN/BUT-R3.01-Wikis/Pattern) **comportemental** qui permet de définir une famille d'algorithmes, de placer chacun dans une classe séparée et de les rendre interchangeables.

L'utilisation de ce patron apporte de la souplesse et une meilleure maintenabilité, mais elle augmente aussi le nombre de classes, ce qu'il convient de justifier.

### Problème

Nous avons une classe principale (le contexte) qui réalise un calcul pouvant se faire de plusieurs façons. À chaque nouvel algorithme, des conditions (`if` / `switch`) s'ajoutent dans cette classe, qui devient de plus en plus volumineuse, difficile à maintenir et à tester. La question est de savoir comment ajouter ou remplacer un algorithme sans avoir à modifier la classe principale à chaque fois.

### Solution

Une **interface** commune pour tous les algorithmes, et une classe **indépendante** par algorithme (les stratégies concrètes) qui implémente cette interface. Le contexte garde une référence vers une stratégie, et lui délègue le calcul. Il ne connaît que l'interface, ce qui permet de changer de stratégie à l'exécution.

## Quand l'utiliser

Voici une liste **non exhaustive** de cas d'utilisation de la stratégie :

* **Calcul d'itinéraire** : choisir entre le trajet le plus court, le plus rapide ou à vélo ;
* **Tri** : trier une liste par nom, par date ou par prix ;
* **Paiement** : régler une commande par carte, par virement ou par portefeuille électronique.

## Exemple

Cette implémentation est basée sur Java 25. Elle représente le premier cas d'utilisation parmi la [liste](https://github.com/Alexandre-SBEGHEN/BUT-R3.01-Wikis/wiki/Strategy#quand-lutiliser) proposée.

```java
// Interface commune (Strategy)
interface StrategieItineraire {
    String calculer(String depart, String arrivee);
}

// Stratégies concrètes
class PlusCourt implements StrategieItineraire {
    @Override
    public String calculer(String depart, String arrivee) {
        return "Plus court : " + depart + " -> " + arrivee;
    }
}

class PlusRapide implements StrategieItineraire {
    @Override
    public String calculer(String depart, String arrivee) {
        return "Plus rapide : " + depart + " -> " + arrivee;
    }
}

class AVelo implements StrategieItineraire {
    @Override
    public String calculer(String depart, String arrivee) {
        return "A velo : " + depart + " -> " + arrivee;
    }
}

// Contexte
class Navigateur {
    private StrategieItineraire strategie;

    public Navigateur(StrategieItineraire strategie) {
        this.strategie = strategie;
    }

    public void setStrategie(StrategieItineraire strategie) {
        this.strategie = strategie;
    }

    public String itineraire(String depart, String arrivee) {
        return strategie.calculer(depart, arrivee); // délégation
    }
}

public class Main {
    public static void main(String[] args) {
        Navigateur nav = new Navigateur(new PlusCourt());
        System.out.println(nav.itineraire("Maison", "Universite")); // Plus court : Maison -> Universite

        nav.setStrategie(new PlusRapide()); // changement à l'exécution
        System.out.println(nav.itineraire("Maison", "Universite")); // Plus rapide : Maison -> Universite

        nav.setStrategie(new AVelo());
        System.out.println(nav.itineraire("Maison", "Universite")); // A velo : Maison -> Universite

        // Variante : l'interface n'a qu'une méthode, une lambda suffit
        nav.setStrategie((d, a) -> "Perso : " + d + " -> " + a);
        System.out.println(nav.itineraire("Maison", "Universite")); // Perso : Maison -> Universite
    }
}
```

## Références

1. Gamma, Helm, Johnson, Vlissides, Design Patterns, Catalogue des modèles de conception réutilisables
2. Freeman, Freeman, Design Patterns, tête la première
3. [Refactoring.guru | Stratégie](https://refactoring.guru/fr/design-patterns/strategy)

## Voir aussi

* [Patron de conception](https://github.com/Alexandre-SBEGHEN/BUT-R3.01-Wikis/Pattern)
* [Objet Composite](https://github.com/Alexandre-SBEGHEN/BUT-R3.01-Wikis/Composite)
