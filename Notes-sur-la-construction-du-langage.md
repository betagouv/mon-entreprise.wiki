Cette suite de notes permet de comprendre certains choix de conception du langage du projet.  

> **Rappel de l'objectif** : écrire dans un format lisible (pour plus de transparence) et interpétable par un ordinateur (pour construire plein d'applications concrêtes, dont des simulateurs de calcul).  

## Un système de variables 

Notre point de départ, c'est un système de deux variables. Des variables ? Voyons-les comme deux *données* du vaste monde des cotisations et taxes.

La première :

```yaml
# Sur une ligne, ce qui suit un dièse est un commentaire pour aider à comprendre le code.
Variable: motif du CDD
description: Un CDD en France doit spécifier un motif bien précis pour être valide légalement
contrainte:
  une possibilité:
    - motif B
    - motif Z
    - motif H
```

La deuxième :

```yaml
Variable: Cotisation CIF CDD
description: C'est une cotisation spécifique au CDD pour la formation de l'employé.
formule de calcul:
  multiplication:
    assiette: salaire brut
    taux: 0.29%
```

Ces fragments de code sont en YAML, un format facile à interprêter (par un ordinateur) mais qui reste lisible.


### Contrainte ou formule de calcul ?

Pour que le système que l'on a décrit plus haut puisse tourner, il faudra qu'on renseigne des valeurs, notamment celle de la première variable, le `motif du CDD`.  La propriété `contrainte` permet justement de contraindre ma saisie à l'une de 3 possibilités.

On peut voir que la variable `cotisation CIF CDD` n'a pas de `contrainte` mais plutôt  une propriété `formule de calcul` qui nous donne un algorithme de calcul utile quand tu ne connais justement pas la valeur de la variable. 

Pourtant, en y regardant de plus près, la `formule` de cette variable n'est vraiment pas compliquée et facilement lisible : elle nous permettrait potentiellement aussi de _contraindre_ la saisie de la valeur de la variable.

On pourrait contraindre la donnée d'entrée à une valeur compatible avec le mécanisme `multiplication`. On pourrait même pousser jusqu'à vérifier que la valeur est compatible avec le domaine qu'autorise la multiplication (par exemple si on sait que l'assiette est toujours positive).


Et puis de même, le mécanisme `une possibilité` (et une seule) nous donne l'information suivante : si l'utilisateur a déjà saisi l'information `motif Z = oui`, alors motif CDD = motif Z. On retrouve donc une notion d'algorithme de calcul.

La frontière est donc floue entre `contrainte` (qui est finalement l'expression d'un *type*) et `formule de calcul`. On va donc confondre ces deux propriétés en une seule, `formule`, qui englobe ces deux usages. 


----------
## Passer de la base des règles au formulaire

Rappel des variables de notre système, toujours les mêmes :

```yaml
Variable: motif du CDD
formule:
  une possibilité:
    - motif B
    - motif Z
    - motif H
```

```yaml
Variable: cotisation CIF CDD
formule:
  multiplication:
    assiette: salaire brut
    taux: 0.29%
```

Si tu n'as pas à disposition la valeur de cette variable (`cotisation CIF CDD = ??`), le moteur peut donc utiliser la formule pour la calculer. S'il lui manque la valeur des dépendances (ex. pour la 1, motif B = `non`,  mais Z et H = `null` : elle ests inconnue; pour la 2, salaire brut est `null`), il proposera un formulaire pour la récupérer.


### Demander les valeurs manquantes

Ajoutons un mécanisme à la formule 2, et une variable 3. Ce sont nos objectifs de calcul. 

```yaml

- Variable: cotisation CIF CDD
  formule:
    non applicable si: motif H
    multiplication:
      assiette: salaire brut
      taux: 29%

- Variable: majoration chômage CDD
  formule:
    non applicable si: motif Z
    multiplication:
      assiette: salaire brut
      taux: 0.22%
```

Pour les calculer, il nous faut maintenant la valeur de `motif H` et `motif Z`, car elle ne sont pour l'instant pas renseignées, rendant les formules des variables non calculables. On a donc deux variables qui dépendent d'une valeur inconnue nécessaire au calcul. Comme dit précédemment, cela nous permet de proposer un formulaire de saisie à l'utilisateur :

```
Motif H est-il vrai pour vous ?
[Oui] [Non]

Motif Z est-il vrai pour vous ?
[Oui] [Non]
```

C'est une première étape, mais elle n'est pas parfaite : étant donné que `motif H`  (et ainsi pour Z) appartient à une liste de possibilités exclusives dans la variable `Motif CDD`, peut-être qu'il serait préférable de les regrouper et poser cette question :


```
Quel est votre motif ?
[Motif B] [Motif Z] [Motif H]
```

Le moteur doit pour cela vérifier si motif H intervient dans un mécanisme de type `une possibilité` pour construire son formulaire de saisie. On commence à apercevoir l'utilité de ce moteur : il peut demander une seule fois la valeur du `motif H` pour calculer plusieurs variables d'objectif. 


> Tout ça peut paraître élémentaire, mais tous ces comportements doivent un par un être définis et implémentés dans le moteur qui gagnera rapidement en complexité


## Éclatement des variables et espaces de nom

Rapprochons-nous encore de la réalité. La formule de `motif CDD` est en fait une imbrication de possibilités :

```yaml
motif CDD:
  - motif classique
    - motif remplacement
    - motif accroissement d'activité
    - motif saisonnier
  - motif contrat aidé
  - motif complément formation
  - motif issue d'apprentissage
```

Les formules d'autres variables, par exemple `indemnité fin de contrat` ou `CID CDD` peuvent alors dépendre des éléments de cette liste de possibilités imbriquées :

```yaml
formule:
  non applicable si:
    une de ces conditions:
      - motif saisonnier
      - motif contrat aidé # on cite une catégorie de motifs, mais qui est une variable utilisable en soi
```

Alors on pourrait représenter la variable `motif CDD` ainsi :

```yaml
Variable: motif CDD
formule:
  une possibilité parmi:
  - Variable: classique
    formule:
      une possibilité parmi:
        - Variable: remplacement
          titre: Contrat de remplacement

        - Variable: usage
          titre: Contrat d'usage
          # formule...
        - Variable: accroissement d'activité
          titre: Motif accroissement temporaire d'activité
  - Variable: contrat aidé
    formule:
      une possibilité parmi:
        - A
        - B
  - Variable: complément formation
    description: le motif complément formation c'est...
  - Variable: issue d'apprentissage
    description: le motif d'issue d'apprentissage c'est ...
```

- L'avantage de cette modélisation, c'est que tout est au même endroit; on évite, pour chaque descente de niveau de l'imbrication, de répéter le _chemin_ de la variable : on factorise de l'information.
- Le problème, c'est que cela nuit vraiment à la lisibilité de la formule `motif` : on perd complètement la vue très synthétique de notre pseudo modèle de départ :

```yaml
Variable: motif
une possibilité parmi:
  - classique
  - contrat aidé
  - complément formation
  - issue d'apprentissage
```

Et finalement, contrairement au mécanisme de `composantes` utilisé dans le corps des `Cotisations`, l'information factorisée n'est pas très conséquent : ce n'est que le chemin.

Une autre modélisation, que l'on retient, consiste donc à éclater les variables en utilisant un système d'**espace de nom**:

```yaml
Salariat . CDD . motif: classique
# espace de nom : nom de la variable
formule:
  une possibilité:
    - remplacement
    - accroissement d'activité
    - saisonnier
```

```yaml
Salariat . CDD . motif : issue d'apprentissage
description: |
  A l'issue d'un contrat d'apprentissage, un contrat de travail à durée déterminée peut être conclu lorsque l'apprenti doit satisfaire aux obligations du service national dans un délai de moins d'un an après l'expiration du contrat d'apprentissage.
```


On pourrait même définir l'espace de nom commun `Salariat . CDD . motif` en en-tête du fichier où est stocké la variable... mais cela nous rendrait trop dépendant du système de fichiers, qui deviendront superflus quand l'édition se fera dans une interface Web.

Pour beaucoup de variables au nom spécifique, il n'est pas souhaitable d'utiliser des espaces de nom, pour ne pas alourdir le code.

> Par exemple, on pourrait définir la variable CDD comme `activité . contrat salarié . CDD`. Mais CDD est un terme non ambigue dans le contexte français.

> À l'inverse, `motif` ou `effectif` sont trop spécifiques pour être laissés dans l'espace de nom global. Quand une variable contiendra `motif` dans son sous-espace de nom, c'est celle-ci qui sera utilisée plutôt que celle d'un autre espace, si elle existe.

Pas de panique, une variable globale pourra quand même être rattachée à quelque chose ! Même si elle n'est pas définie dans un espace de noms, `CDD` sera quand même utilisée dans `contrat salarié` commune une des valeurs de `type de contrat` (ou mieux à l'avenir !). Le moteur se chargera de retrouver son attache.


Quand on créée par exemple la variable `CDD: motif`, donc la variable motif dans l'espace de nom CDD, et qu'on continue avec une variable `CDD . motif . classique` on fait deux choses :
- si la variable `motif` a une propriété `valeur`, on créée un espace pour pour stocker la valeur de cette variable
- on créée aussi un espace de nom associé à cette variable, qui va héberger des variables qui y sont liées et vont souvent intervenir dans la formule de la valeur de `motif`

>  la note "typer les variables" peut être lue à la suite de celle-ci.




