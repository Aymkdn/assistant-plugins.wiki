### *Attention* : il existe maintenant [Node v8 qui est fourni en package pour Synology](https://www.synology.com/en-global/dsm/packages/Node_js_v8). Tentez d'abord d'installer celui-ci ! Si cela fonctionne, il suffit ensuite de [suivre l'installation classique](https://aymkdn.github.io/assistant-plugins/#-installation). Par contre, si cela ne fonctionne pas, ou que vous n'avez que le package v6 de disponible, alors vous pouvez tenter la procédure décrite ci-dessous.

***

Ce guide est expérimental puisque je ne possède pas de NAS, mais seulement un simulateur de DSM3615xs avec 
**DSM 5.2-5644**. Je modifierai/améliorerai ce guide au fur et à mesure que j'aurai des retours des utilisateurs.

### 1. Installation de Node

On va installer **opkg** en suivant les instructions données [sur le site skyminds](https://www.skyminds.net/nas-synology-installer-entware-ipkg-applications/) (si vous avez des difficultés, [ouvrez un issue](https://github.com/Aymkdn/assistant-plugins/issues) et je vous aiderai) : 

Une fois **opkg** installé, on va vérifier qu'on a accès aux commandes (chez moi ça ne s'est pas fait) pour cela on tape : 
```bash
which opkg
```

Si cela ne retourne rien, alors éditer le fichier `/root/.profile` (ou `/etc/profile` selon les cas) pour modifier la ligne ci-dessous : 
```
PATH=/sbin:/bin:/usr/sbin:/usr/bin:/usr/syno/sbin:/usr/syno/bin:/usr/local/sbin:/usr/local/bin
```
En ajoutant `:/opt/bin` à la fin, pour avoir : 
```
PATH=/sbin:/bin:/usr/sbin:/usr/bin:/usr/syno/sbin:/usr/syno/bin:/usr/local/sbin:/usr/local/bin:/opt/bin
```

On enregistre le fichier. Et pour que ce soit pris en compte immédiatement (sans devoir se reloguer), on va taper dans la console : 
```bash
PATH=$PATH:/opt/bin
export PATH
```

Maintenant `which opkg` devrait retourner : `/opt/bin/opkg`

On peut passer aux choses sérieuses en installant quelques paquets : 
```bash
opkg install bash nano grep busybox
```

On passe sous bash en tapant : 
```bash
bash
```

Le prompt va changer de `Syno>` à `bash-4.3#`.

On va maintenant devoir installer une version plus récente de `grep`. Pour cela : 
```bash
cd /root/
opkg install gcc make tar wget
wget http://ftp.gnu.org/gnu/grep/grep-3.1.tar.xz
tar xf grep-3.1.tar.xz
rm -rf grep-3.1.tar.xz
cd grep-3.1
./configure --prefix=/opt
make
make install
mv /bin/grep /bin/grep_legacy
ln -s /opt/bin/grep /bin/grep
```

On installe maintenant `nvm` : 
```bash
cd /root/
wget --no-check-certificate -qO- https://raw.githubusercontent.com/creationix/nvm/v0.33.11/install.sh | bash
export NVM_DIR="$HOME/.nvm"
[ -s "$NVM_DIR/nvm.sh" ] && \. "$NVM_DIR/nvm.sh"
```

Et finalement : 
```bash
nvm install node
```

Vous aurez peut-être des erreurs (*! WARNING: Version 'node' does not exist.*), mais elles peuvent être **ignorées**.

Vérifier si cela a fonctionné en tapant : 
```bash
node -v
```

Si cela retourne une version de Node (par exemple *v9.3.0*), alors on est bon.

Une dernière étape : 
```bash
which node
```
Va retourner un chemin (par exemple */root/.nvm/versions/node/v9.3.0/bin/node*) que l'on va utiliser pour créer un alias : 
```bash
ln -s /root/.nvm/versions/node/v9.3.0/bin/node /opt/bin/node
```

Et on fait pareil pour `npm` : 
```bash
which npm # retourne quelque chose comme /root/.nvm/versions/node/v9.3.0/bin/node
ln -s /root/.nvm/versions/node/v9.3.0/bin/npm /opt/bin/npm
```

Et voilà :-)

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

### 8. Lancer le programme au démarrage

Une fois que tout a été testé et que cela fonctionne, il est possible de passer le programme en tâche de fond et qu'il se relance au démarrage.

L'interface du Synology permet de programmer le lancement de script au démarrage. Il faut utiliser **Task Scheduler** et entrer `node /root/assistant-plugins/index.js > /var/log/assistant-plugins.log &`: 
![synology_scheduler](https://user-images.githubusercontent.com/45542956/49371083-8fd09780-f6f6-11e8-97d6-4456bec914e8.JPG)

Si cela ne fonctionne pas après un redémarrage, ou si vous n'avez pas cette option dans votre interface, alors il faudra le faire en mode *console* en installant des packages :
```bash
opkg install cron
export VISUAL=nano; crontab -e
```

On entre alors dans le crontab où on copie/colle la ligne ci-dessous : 
> @reboot /opt/bin/node /root/assistant-plugins/index.js > /var/log/assistant-plugins.log &

On enregistre puis on vérifie en tapant : 
```bash
crontab -l
```

Et ça devrait retourner : 
> bash-4.3# crontab -l  
> \# DO NOT EDIT THIS FILE - edit the master and reinstall.  
> \# (/tmp/crontab.XXXXWPBp21 installed on Sun Jan  7 12:09:01 2018)  
> \# (Cron version V5.0 -- $Id: crontab.c,v 1.12 2004/01/23 18:56:42 vixie Exp $)  
> @reboot /opt/bin/node /root/assistant-plugins/index.js > /var/log/assistant-plugins.log &

Maintenant on redémarre la machine pour vérifier que tout est bon.  
On pourra vérifier les logs du programme en tapant : 
```bash
tail /var/log/assistant-plugins.log
```