# Installation et mise en œuvre

## Sous Mac OS X

NB. Ce sont mes notes d'installation, je ne sais pas si c'est suffisant et généralisable. N'hésitez pas à modifier ou compléter ce wiki au besoin.

Installation de Node.js à l'emplacement :

	/usr/local/bin/node

et de npm à l'emplacement :

	/usr/local/bin/npm

Pour créer dans le répertoire du projet (D3) un fichier `package.json`:

	npm init

Installation de Babel, un transpileur de ES6 vers ES5.

Pour lancer la conversion, se placer dans le répertoire D3 et :

	./node_modules/babel-cli/bin/babel.js script.js -o lib/script.js