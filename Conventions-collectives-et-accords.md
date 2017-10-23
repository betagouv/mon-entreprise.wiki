Pour discuter librement du sujet qui est consolidé ici, rendez-vous sur [cette issue](https://github.com/sgmap/syso/issues/113).

Dans le simulateur d'embauche, nous traitons les cotisations sociales, taxes, impôts, aides, réductions qui impactent la somme à payer mensuellement par l'entreprise pour embaucher et celle que le salarié touchera sur son compte bancaire. 

Il faut bien comprendre que nous traitons donc de plusieurs codes : sécurité sociale, impôts, travail... Et inversement, quand on parle de "droit du travail du salarié", par exemple de son salaire minimum, mieux vaut être capable de lui parler de salaire net : les outils pratiques pour les citoyens sont traversent les codes. 

Les conventions et accords collectives sont des documents nécessaire à tout employé du privé, car ils complètent le code du travail. De plus en plus, connaître simplement le code du travail a peu d'utilité pratique pour le salarié ou le patron. 

En caricaturant, un salarié n'est pas avancé sur son droit du travail tant qu'il n'a pas consulté la chaîne complète droit du travail - conventions de son entreprise - accords de son entreprise sur chaque sujet précis. 
 
> Par exemple, le code du travail peut me donner droit à une prime de précarité de 1776€ (pour un CDD d'un an au SMIC) mais mes conventions vont en fait la réduire à 1243€, soit 500€ en moins ! 


### Où sont les données ?

**Les conventions collectives** sont disponibles en PDF ou sur la [`base kali`](https://www.data.gouv.fr/fr/datasets/kali-conventions-collectives-nationales/) en XML structuré, donc exploitable, mais compliqué. 

**Les accords d'entreprise** (40 000 signés par an) devraient être disponible en fin 2017, au mieux en tant que fichiers .doc. Au pire en images seulement exploitables après une analyse OCR. 

Cette publication est limitée de deux façons (précisée dans un [décret de mai 2017](https://www.legifrance.gouv.fr/eli/decret/2017/5/3/ETST1708594D/jo/texte)): 
- certaines parties d'accord resteront privées pour des questions de secret des affaires
- certains accords seront anonymisés, et on ne sait pas vraiment si c'est la mention de l'entreprise qui sera effacée ou juste celle des négociateurs humains.

En plus, ils seront "anonymes" pendant 1 an (probablement le temps d'appliquer ces 2 exceptions au stock). 


### Quels outils peut-on proposer ?

On peut aujourd'hui imaginer 3 outils. 

- Trouver puis lire ses conventions de façon fluide sur le Web

Aujourd'hui totalement faisable pour les conventions collectives en utilisant [le service de recherche d'entreprise](https://sirene.entreprise.api.gouv.fr/) en développement sur data.gouv.fr, les règles NAF/APE -> conventions, la base KALI, et une interface libre du genre [devdocs.io](http://devdocs.io/).

- Explorer et comprendre un texte

Ex. je viens d'être embauché et je veux pouvoir découvrir mon droit du travail. Par exemple découvrir que ma convention + mon ancienneté m'assurent un salaire minimum. 

Une fois les textes annotés (tag "salaire", "égalité salariale", "complémentaire", "prime"... attachés à des paragraphes précis), on pourra imaginer une intégration de bouts de texte sur les pages /regle impactées.

> Sur la page `regle/salaire brut`, afficher les sections des conventions collectives que nous avons indexées qui parlent du `salaire`, de `rémunération`, d'`avancement de la rémunération`, de l'`égalité de rémunération` etc. Plus actionnable : lier les mentions "primes de précarité", "prime fin de contrat", "prime CDD" etc. des textes à la page /regle/prime fin de contrat.


- **Calculer mes droits finaux sur un sujet**

Maintenant que je sais que mon droit parle d'un salaire minimum, je peux utiliser une interface pour le calculer. Ce calcul intègre tous les niveaux du droit du travail et les règles de priorité qui les lient pour me sortir le résultat final. 

Ce dernier outil est extrêmement compliqué à implémenter, l'urgence est donc... de commencer à le faire, sur un sujet très restreint. 

Les deux outils précédents peuvent être vus comme nécessaires à la réussite du troisième. Par exemple, des stats de consultation des textes nous permettraient d'identifier les sujets souvent consultés... donc peut-être souvent mal compris. 



À noter, l'utilisateur peut être un salarié, un patron, ...


