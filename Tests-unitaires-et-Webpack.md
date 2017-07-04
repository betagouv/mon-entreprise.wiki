Actuellement l'application est assez fortement couplée à Webpack:
- le fichier `load-rules.js` utilise `require.context` qui est spécifique à Webpack
- un loader YAML permet par ailleurs de charger divers fichiers YAML
- un loader Nearley permet de charger la grammaire des expressions compactes
- des alias simplifient l'écriture des require()

Deux techniques permettent l'utilisation de tests unitaires dans ce contexte.

La première est basée sur mocha-webpack et reproduit pour l'exécuteur Mocha, qui tournera dans Node, le processus de compilation de bout en bout pour le browser. La cible est "npm test" ce qui permet la compatibilité avec notamment CircleCI.

Pour obtenir des tests beaucoup plus rapides, la cible "test-fast" est inspirée de [cet article](https://medium.com/@TomazZaman/how-to-get-fast-unit-tests-with-out-webpack-793c408a076f):
- on exécute avec babel-node
- on fournit un runner mocha se substituant à l'exécutable principal
- on utilise require.extensions pour émuler le chargement des YAML et de la grammaire
- on émule les alias avec un plugin babel

A la différence de l'article, on embarque une copie presque complète du runner Mocha, ce qui permet d'avoir la même interface pour les deux cibles.