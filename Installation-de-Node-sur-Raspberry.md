On va d'abord vérifier si `node` est déjà installé avec la commande : `node -v`

Si la console retourne : `La commande « node » est introuvable`, cela signifie qu'il n'est pas installé. Voir la suite : [Installation](#Installation). 
 
Si la console retourne une version, alors vérifier qu'il s'agit d'une version récente (> v8.x.x).  
Si c'est une vieille version (par exemple v0.10.29), alors commencer par désinstaller cette version avec : `sudo apt-get remove nodejs`, puis passer à l'[Installation](#Installation).

### Installation

Commencer par mettre à jour le système avec les commandes : 
```bash
sudo apt-get update
sudo apt-get upgrade
```
Cette opération peut prendre un certain temps, selon depuis quand le système a été mis à jour pour la dernière fois.

Ensuite on va installer Node en récupérant les sources depuis [http://nodejs.org/dist/](http://nodejs.org/dist/) (par exemple la dernière version disponible en version **linux-armv6l**) : 
```bash
cd ~
wget http://nodejs.org/dist/v9.3.0/node-v9.3.0-linux-armv6l.tar.gz
```

On décompresse : 
```bash
tar xvzf node-v9.3.0-linux-armv6l.tar.gz
rm -rf node-v9.3.0-linux-armv6l.tar.gz
```

Ensuite, pour pouvoir utiliser les commandes `node` et `npm` de partout on tape : 
```bash
sudo ln -s ~/node-v9.3.0-linux-armv6l/bin/node /usr/bin/node
sudo ln -s ~/node-v9.3.0-linux-armv6l/bin/npm /usr/bin/npm
```
Maintenant, taper `node -v` et cela devrait retourner **v9.3.0**.
