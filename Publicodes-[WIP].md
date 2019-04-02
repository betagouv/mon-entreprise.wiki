Les publicodes sont des algorithmes de calcul destinés à être publiés.

Le framework du même nom permet alors de :
 
- poser les bonnes questions à l'utilisateur sur une page Web dans le but de faire le calcul, qui peut être numérique ou logique (arbre de décision) : simuler un salaire, une taxe, le bon tarif d'un abonnement d'électricité, etc.
- publier les détails du calcul sur un site Web, pour le rendre accessible à tous.
- faire du thé : blanc, vert, parfumé au jasmin etc.

Aujourd'hui, beaucoup de modèles de calcul importants se cachent : 
- dans des feuilles excel de type `calculateur_2.6.xlsx` non documentées que l'on s'envoie par mail entre collaborateurs. 
- ou dans du code python, javascript, php sur un serveur, lisible et modifiable seulement par un développeur qui s'investit plusieurs jours. 

En général, ce code caché s'accompagne alors d'une documentation texte complètement séparée, incomplète et imprécise. Ici nous partons du principes que le code doit lui-même représenter la documentation du calcul, lisible donc par tous dans le contexte personnalisé de sa situation (les données du modèle qu'il a lui-même saisi).

Le framework est particulièrement adapté aux administrations, qui produisent beaucoup de lois, et donc beaucoup de calculs, tout en ayant l'obligation légale de les ouvrir et de les expliquer.

Ce framework propulse déjà 2 sites en production, [mon-entreprise.fr](https://github.com/betagouv/syso) and [futureco](https://github.com/laem/futureco). 

# En pratique

Cet idéal passe aujourd'hui par une étap de compris : un code lisible écrit en français dans le format YAML, qui fait appel à des fonctions que l'on nomme mécanismes écrites en Javascript. 

Par exemple, pour un modèle de calcul fiscale, le code YAML ressemble à ça : 

```
- nom: assiette
  format: €

- nom: base variable
  formule: 
    variations: 
      - si: région = 'terre du milieu'


- nom: Taxe sur la fortune
  formule:
    barème:
      assiette: assiette
      multiplicateur: base variable
      tranches:
        - en-dessous de: 1
          taux: 4.65%
        - de: 1
          à: 3
          taux: 3%
        - au-dessus de: 3
          taux: 1%
```
 