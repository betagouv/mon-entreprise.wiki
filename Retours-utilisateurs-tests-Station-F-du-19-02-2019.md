## Problèmes identifiés 
### Bugs
- Après avoir renseigné le nom de l'entreprise, le clic sur le bouton "OK et simuler" ne marchait pas pour une auto-entreprise

### Simulateurs
- une auto-entreprise d'avant 2019 dans la simulation actuelle va penser qu'elle a droit à l'ACRE.
    - :bulb: On peut mettre un avertissement "pour une entreprise créée en 2019" sur les simulateurs. Pour les autres, on peut reposer sur la recherche d'entreprise, mais on a un problème pour ceux qui ont demandé à ne pas être dans la base publique. Deux solutions : est-ce qu'on peut avoir accès à l'API entreprise pour voir *toutes* les entreprises, et ne retourner que la date de création, qui alors désactiverait l'ACRE ?
- Pour une auto-entreprise, ne pas parler de "dirigeant" dans le bouton "simuler la rémunération du dirigeant" : risque de ne pas se reconnaître dans le terme dirigeant et ne pas cliquer.
- Remplacer le titre de année d'activité par "ACRE" ?
- un retour que je partage : on a trop de texte, trop de boutons sur les pages simulateur. Trop d'informations pour toutes les comprendre. 
    - :warning: J'ai eu le retour inverse : pas assez de détails, trop d'espace blanc inutilisé, polices trop grosse [sur bureau]. Il faut qu'on en discute

- Soit enlever les liens vers les pages /doc sur les simulateurs, mais à mon avis c'est une mauvaise idée pour des questions de SEO, soit améliorer les pages /doc pour bien faire comprendre que l'on est dans le détail. Par exemple avec un style visuel complètement différent, ou un bandeau bien visible "documentation". A voir dans les questions de graphisme ?
    - :question: Je ne compends pas le besoin. Qu'est-ce qui n'a pas fonctionné exactement ?
- mettre un avertissement sur les pages simuation et checklist d'embauche quand l'entreprise de la situation est une auto-entreprise : il est déconseillé d'embaucher dans ces situations, expliquer pourquoi.
    - :warning: Je pense qu'il faudrait carrément enlever ces parties pour l'auto-entreprise. Quitte à avoir un bouton "je veux embaucher" pour les micro, qui affiche une page spécifique explicant pourquoi ce n'est pas une bonne idée (même si c'est possible) et comment changer de régime.
- il serait bon d'aligner les boutons des questions à choix multiples, par exemple l'année d'activité, pour que les changement dans les résultats de simulation au clic soient visibles sur l'écran d'un téléphone.
- Le bouton mensuel / annuel doit être situé avant le simulateur
- Le texte d'explication doit être situé avant le simulateur 
- Le simulateur AS doit integrer le brut / net avant impôts
- Dans le cas d'une entreprise à plusieurs salarié, on ne devrait pas parler de 'CA' 
- On ne voit pas qu'on peut affiner une simulation via les quicklink.    
- Ajouter un lien vers simuler un salarié depuis la simulation dirigeant
- La question avantage en nature ne devrait pas poper en premier, ou alors être moins ambigüe (confondue avec ticket restau)
- Les suggestions ne sont pas très visible sur mobile 
- L'infobulle des questions ne devrait pas apparaitre au dessus de la question
- La simulation n'est pas sauvegardée lorsqu'on revient sur la page (localstorage desactivé)
- Le CTA affiner la simulation est invisible en dessous des résultat 
- On ne sait pas qu'il y a quelque chose en dessous de la distributions des cotisations. Il faudrait avoir déjà les deux onglets, comme lorsque l'on commence à répondre aux questions
- Le texte "plus de questions !" n'est pas très positifs
- Fusionner le contenu informatif de la branche "chomage" et l'explication du calcul de la cotisations. Ou avoir un lien plus clair
- Le surlignage en jaune n'est pas compris tout de suite. Trouver d'autres moyens pour spécifier la règle qui s'applique à la situation    
### Guide de création
- j'ai eu la question : "et ce statut juridique, je peux le changer facilement ?". Passer de EI à SAS pour s'associer ?
- le bouton "comparer ces régimes" était vu comme étrange, car du même style que les boutons <- et -> en bas mais aligné à gauche, ça semble étrange, pas envie de cliquer.
- sur les pages de création d'entreprise, gros intérêt à voir plus de détails sur la création en pratique : ça peut se faire dans le privé (400€) ou dans le public (200€), ça prend x semaines environ.
- Pour la comparaison des régimes : sur bureau, il faudrait aligner dans un tableau les éléments de la liste qui sont du même thème (retraite, etc.). Ca permet de scanner plus rapidement les différence entre les régimes.
### Checklists
- L'affordance de la checklist est très faible. 2 zones cliquable qui aboutissent à des actions différentes, mais pas différenciées visuellement.
- Lorsqu'on suit le lien pour connaître sa caisse de retraite, on a besoin de son IDCC. Il faudrait le préciser avant.
- Le lien du Tese manque d'informations contextuel "on m'a largué là"
- Expliciter ce que veut dire "DSN"
- Le liens vers la page service-public contrat de travail apporte peu de valeur, et perd l'utilisateur
### Navigation
- Le bouton précédent doit revenir à la question d'avant
- Il y a des liens qui ne remontent pas en haut de la page
- lors du parcours sur le site, on peut cliquer sur un lien et être déconnecté de son compte.  
- retour unanime : le menu de navigation n'est pas reconnu en haut. Je pense que le principal problème c'est que le menu de la page d'accueil n'est pas reconnu par la suite. :bulb: Remplacer le menu du haut par "ma situation" et un bouton "Menu" très explicite qui permet de revenir sur l'accueil pour choisir une autre section, + renforcer les boutons précédent / suivant en bas de page ?
- quand on a rempli des données, par exemple le statut SAS, ou encore renseigné son entreprise, il faut faire comprendre qu'on a intégré ça. Par exemple avec un bouton "ma situation" toujours au même endroit sur toutes les pages, et aussi en introduction des simulateurs : nous vous affichons ce simulateur pour les assimilés car votre entreprise est une SAS. 
    - Je pense que ça fait doublon avec la situation
    - :+1: J'ai eu le même 
### Divers
- Le bouton "Signaler une erreur" est restreint et negatif. Trouver une formation plus englobante et positive.
- Mettre en avant le côté ouvert, contributif et le respect de la vie privée avec une phrase dans le footer.

### Feature request
- La taxe sur les salaires pour le secteur bancaire
- La possibilité de partager une simulation "sur slack"
- La possibiltié de voir d'un seul coup les variables de la simulation et de les modifer pour voir leur effet (vue 'expert') 
- Voir où l'on en est sur la situation qu'on a rempli. "Ma situation"
- Les statuts de l économie sociale et solidaire sont absents : sas ayant la qualité ess, scic, scop, etc. De même pourquoi ne pas offrir le choix de l entrepreneuriat salarié = le choix de créer seul mais dans une structure collective comme par exemple la coopérative d activité et d emploi ? Retour du 13 Fév

## Points positifs : 
- les utilisateur ont aimé la page de comparaison des régimes juridiques, c'est un travail inédit.
- un utilisateur a adoré la checklist de création
- l'explication "où vont vos cotiz" sur le simulateur embauche est super apprécié, et demandé pour les simulateurs des indépendants.
    - :+1: j'ai eu le même retour



# Retours divers : 
- j'ai eu 2 fois le retour sur la autoentrepreneur.urssaf.fr. Je pense que les problèmes découlent du fait que le site cumule nouvelle interface et anciennes briques.
- le formulaire de création est très compliqué, pas traduit ni traductible automatiquement par Google

# Testeurs
## WILOV
- Entreprise "WILOV" de 3 associées, qui ne se rémunèrent pas
- Secteur de l' "insure tech" (assurance en ligne)
- Création en aout 2016, en cours de commancer une deuxième levée de fond
- Font appel a des freelances pour le dev & design
- 4 commerciaux en presta qu'ils envisagent d'internaliser, et se posent la question de l'embauche  (cout, process, - etc)
- A utilisé Payfit pour l'embauche d'un stagiaire, mais pas satisfait :  
    - Cher
    - Ils ont fait des erreurs DNS, elle a du contacter le support
    - Pas d'aide pour choisir la bonne caisse de etraite
    - Pas de prise en compte de la taxe sur les salaires
    - Par contre, l'utilisation est "géniale"
- A fait appel a un premier expert comptable "catastrophique", et "pas assez digital"
- N'as pas eu de difficultés particulière à créer l'entreprise car ancienne Business Angel

### Déroulement Test   
- Clique sur 'estimer les cotisations' (pas de test de création) :white_check_mark:
- Clique sur 'retrouvermon entreprise', et retrouve l'entreprise avec succès  :white_check_mark:
- Simulation DIRIGEANT 
- Gros blocage.
    - "On ne dit pas si c'est mensuel ou annuel" 
    - "A quoi ça sert ?"
    - "Je ne vois pas pourquoi j'ai besoin d'un CA ?"
- Rentre un revenu net
    - Avant impot au lieu de après impot
     - "J'ai besoin d'un salaire"
- Ah, le CA, c'est "combien ça coute à la boite"
- Cas du secteur banquaire exonéré de TVA mais qui paye la taxe sur le salaire (pas pris en compte dans le simu)
- Explication en dessous "ah, j'aurais mieux compris avec ça, mais je ne lis pas avant, vu que c'est en dessous"
- Partir d'un BRUT ou d'un NET avant impot "tout le monde réfléchi en brut"
- Pas de clique sur les questions, sauf quand je lui indique. 
- Pour l'année d'activité : "Je ne sais pas ce que ça change"

#### Simulation Salarié :
- "Je l'ai testé hier, mais il n'y a pas la JEI"
- "Ou le crédit impot innovation"
- Question avantage en nature : "nourriture = ticket restau ?"
- Question vélo: "si je met non, il va me compter la carte navigo ?"
- Les suggestions sont très appreciée. Mais pas vu lors du test sur mobile. 
- A cliqué sur précédent pour revenir à la question d'avant  
- "J'ai bien aimé [la vue des] cotisations" : "J'ai vu que le chômage, c'était que dalle"
