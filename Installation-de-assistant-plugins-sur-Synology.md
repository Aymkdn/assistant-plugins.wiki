Ce guide est expérimental puisque je ne possède pas de NAS, mais seulement un simulateur de DSM3615xs. Je modifierai/améliorerai ce guide au fur et à mesure que j'aurai des retours des utilisateurs.

### 1. Installation de Node

On va installer le paquet **Debian Chroot** depuis https://synocommunity.com/ en utilisant le gestionnaire de package.

Pour cela, on se rend dans l'interface Synology, puis dans **Centre de Paquets > Paramètres**.
* Dans l'onglet **Général**, sélectionner **N'importe quel éditeur** pour **"Autoriser l'installation de paquets publiés par"**.
* Dans l'onglet **Sources de paquet**, cliquer sur le bouton **Ajouter**, puis mettre **"SynoCommunity"** pour le nom et http://packages.synocommunity.com/ pour l'emplacement

Cliquer sur *OK* pour fermer les paramètres puis sur le bouton **Actualiser**. Maintenant, se rendre dans l'onglet vertical **Communauté** et chercher le paquet **Debian Chroot** qu'on installe.

Une fois installé, on s'assure de choisir **"Lancer"** dans le groupe d'actions.

Maintenant on va se connecter en SSH à notre Synology (en allant dans **Panneau de Configuration > Mode Avancé > Applications > Terminal & SNMP > Terminal > Activer le service SSH**).

On utilise un logiciel (comme [Putty](https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html)) pour se connecter à l'adresse IP de notre Synology (par exemple *192.168.0.12*) sur le port **22** (ou celui que vous avez indiqué quand vous avez activé le service SSH).

Au moment du login, entrer **root**, et pour le mot de passe, c'est celui qui est utilisé pour se connecter à l'interface du Syno.

Vous devriez avoir une invite comme celle-là : 
> ```bash
> Syno> 
> ```

On va alors taper : 
```bash
/var/packages/debian-chroot/scripts/start-stop-status chroot
```

Ce qui va donner une nouvelle invite : 
> ```bash
> root@Syno:/#
> ```

On se trouve maintenant à l'intérieur de Debian. On met à jour : 
```bash
apt-get update && apt-get upgrade
```

On peut aussi configurer son environnement avec : 
```bash
apt-get install locales nano
dpkg-reconfigure locales
dpkg-reconfigure tzdata 
```


Une fois tout à jour, on installe [nvm](https://github.com/creationix/nvm/) : 
```bash
cd ~
apt install nano
wget -qO- https://raw.githubusercontent.com/creationix/nvm/v0.33.8/install.sh | bash
export NVM_DIR="$HOME/.nvm"
[ -s "$NVM_DIR/nvm.sh" ] && . "$NVM_DIR/nvm.sh"
```

Ensuite, on installe node : 
```bash
nvm install node
```

Si tout se passe bien, vous devriez avoir la dernière version de Node : 
```bash
node -v # retourne v9.3.0
```

On va rajouter deux lignes dans le fichier `.bashrc`. Pour cela on ouvre notre fichier : 
```bash
nano ~/.bashrc
```
Puis on y ajouter les deux lignes ci-dessous : 
> export NVM_DIR="$HOME/.nvm"
> [ -s "$NVM_DIR/nvm.sh" ] && . "$NVM_DIR/nvm.sh"

On enregistre (avec CTRL-X puis 'Y').

### 2. Création des Comptes IFTTT et Pushbullet

* Se créer un compte sur [IFTTT](http://www.ifttt.com/) (c'est gratuit)
* Se créer un compte sur [Pushbullet](https://www.pushbullet.com/) (c'est gratuit) 

### 3. Téléchargement

On va télécharger trois fichiers qu'on va placer dans le répertoire **~/assistant-plugins/** : 
```bash
mkdir ~/assistant-plugins
cd ~/assistant-plugins
wget https://raw.githubusercontent.com/Aymkdn/assistant-plugins/master/docs/install/package.json
wget https://raw.githubusercontent.com/Aymkdn/assistant-plugins/master/docs/install/index.js
wget https://raw.githubusercontent.com/Aymkdn/assistant-plugins/master/docs/install/postinstall.js
```

**ATTENTION** : toutes les commandes suivantes sont à faire dans le dossier **~/assistant-plugins/** créé juste au-dessus.

### 4. Ajout des plugins souhaités

Par exemple, si vous voulez installer le plugin pour [piloter la Freebox](https://aymkdn.github.io/assistant-plugins/?plugin=freebox) (**assistant-freebox**), il faut taper : 
```bash
npm install assistant-freebox --save
```

Et on fera de même pour les plugins qu'on souhaite installer.

### 5. Installation finale

Maintenant on termine avec la commande : 
```bash
npm install --loglevel error && npm run-script postinstall
```

Des erreurs peuvent apparaitre durant cette étape, mais normalement elles peuvent être ignorées.

### 6. Configuration

Se reporter à [la documentation](https://aymkdn.github.io/assistant-plugins/#-configuration).

### 7. Lancer le programme

Une fois la configuration mise dans `configuration.json` on peut lancer le programme : 
```bash
node index.js
```

Le programme devrait retourner : 
> ```
>   [assistant] 1 plugins trouvé.
>   [assistant] Chargement du plugin 'freebox'   
>   [assistant-freebox] Récupération des chaines télé sur free.fr...   
>   [assistant-freebox] Récupération des chaines sur free.fr terminée !  
>   [assistant-freebox] Plugin chargé et prêt.  
>   [assistant] Prêt à écouter les commandes via PushBullet  
> ```

Tout est prêt.

S'assurer maintenant de bien activer les applets sur IFTTT pour les commandes souhaitées.

### 8. Mettre en tâche de fond

Une fois que tout a été testé et que cela fonctionne, il est possible de passer le programme en tâche de fond (et qu'il se relance au démarrage).

Pour se faire, taper les commandes suivantes :
```bash
cd ~/assistant-plugins/
npm install pm2 -g
```

Si vous avez l'erreur `npm ERR! Cannot read property 'length' of undefined`, alors ouvrir le fichier `~/.nvm/versions/node/v9.3.0/lib/node_modules/npm/node_modules/worker-farm/lib/farm.js` et mettre `maxConcurrentWorkers` à **1**. Puis on recommence les commandes ci-dessus.

*en cours de rédaction*