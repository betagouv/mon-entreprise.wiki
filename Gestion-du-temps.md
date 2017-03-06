Il y a plusieurs aspect dans la gestion du temps.
Une période, c'est par exemple le mois d'avril 2017.
Un type de période, c'est par exemple le mois. Mais ça peut aussi être le jour ouvré.


- les entrées du système doivent pouvoir être spécifiées pour plusieurs types de période possibles.

Par exemple, le type sur lequel le salaire de base est entré pourrait différer en fonction des cas d'utilisation du calculateur :
	- CDD court : salaire horaire
	- CDI ingénieur : salaire annuel
	- CDI non-cadre : salaire mensuel


- il y a une nécessité de pouvoir *convertir* ces variables dans d'autres types de périodes, et ceci en dehors de la formule de la variable, pour que cette conversion temporelle (qui doit de toute façon être faite pour que la formule corresponde à la loi) n'obstrue pas la lisibilité du code. Quand c'est possible, cette conversion doit se faire de façon implicite. 

Par exemple, l'indemnité de congés payés nécessite de manipuler le salaire par jour ouvré, et ce calcul n'est pas trivial.

- les deux points précédents permettent de faire une simulation simplifiée à la volée (par exemple une feuille de paie) sur une période abstraite non ancrée dans le calendrier. Mais une simulation qui se veut proche de la réalité ou qui veut par exemple calculer des aides (sociales, entreprise) doit s'ancrer dans une période concrête.

Cela permet par exemple de calculer le salaire de l'employé sur les 3 derniers mois, pour lui verser une aide sociale. Ou de vérifier que le contrat qui lie l'employé à l'entreprise a été signé dans les 6 derniers mois, pour verser à celle-ci une aide à l'embauche.

Voir la [doc](https://doc.openfisca.fr/coding-the-legislation/35_periods.html#calculating-dependencies-for-a-specific-period) d'OpenFisca sur le sujet.


