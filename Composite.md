# Objet Composite

## Présentation
L'**objet composite** est un [**patron de conception**](Pattern) qui permet le tratement d'objets agencés sous forme d'**arborescence**.

L’utilisation d’une structure en arbre apporte de nombreux avantages mais
aussi son lot d’inconvénient qu’il convient de résoudre afin d’améliorer son
efficacité.

### Problème
Nous avons des objets **atomiques** (feuilles), et plusieurs **groupes** d'objets (nœuds), qui peuvent alors eux-mêmes contenir d'autres objets atomiques et groupes. La question est de savoir comment utiliser et manipuler un élément atomique et un groupe de la même façon, sans que cela devienne trop complexe en temps et en espace. Cette question peut se poser lorsque le traitement du groupe dépend du traitement de ses enfants, qu'ils soient eux-mêmes aussi groupes ou non.

### Solution
Une **interface** commune pour chaque feuille (objet) et chaque nœud (groupe). Le nœud garde alors une liste d'éléments de ce type et délègue l'appel du traitement à chacun d’entre eux.

## Quand l'utiliser
Voici une liste **non exhaustive** de cas d'utilisation de l'*objet composite* :
- **Commande dans une boutique** : obtenir le coût total d'une commande contenant des articles (feuilles) et des sous-commandes (nœuds) ;
- **Systèmes de fichiers** : Calculer la taille totale (en octets) d'un répertoire contenant des dossiers (nœuds) et des fichiers (feuilles) ;
- **Web** : Traitements du DOM HTML.

## Exemple
Cette implémentation est basée sur *Java 25*. Elle représente le premier cas d'utilisation parmi la [liste](#quand-lutiliser) proposée.

```java
import java.util.ArrayList;
import java.util.List;

// Interface commune (Component)
interface Commandable {
    double getPrix();
}

// Feuille
record Article(String nom, double prix) implements Commandable {
    @Override
    public double getPrix() {
        return prix;
    }
}

// Composite
class Commande implements Commandable {
    private final List<Commandable> elements = new ArrayList<>();

    public void ajouter(Commandable c) {
        elements.add(c);
    }

    @Override
    public double getPrix() {
        double total = 0;
        for (Commandable c : elements) {
            total += c.getPrix(); // article ou sous-commande
        }
        return total;
    }
}

public class Main {
    public static void main(String[] args) {
        Commande sousCommande = new Commande();
        sousCommande.ajouter(new Article("Souris", 25));
        sousCommande.ajouter(new Article("Tapis", 10));

        Commande commande = new Commande();
        commande.ajouter(new Article("Clavier", 60));
        commande.ajouter(sousCommande);

        System.out.println(commande.getPrix()); // 95.0
    }
}
```

## Références
1. Gamma, Helm, Johnson, Vlissides, *Design Patterns, Catalogue des modèles de conception réutilisables*
2. Freeman, Freeman, *Design Patterns, tête la première*
3. [Refactoring.guru | Composite](https://refactoring.guru/fr/design-patterns/composite)

## Voir aussi
- [Patron de conception](Pattern)
- [Stratégie](Strategy)

