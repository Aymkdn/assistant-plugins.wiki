Ce guide est expérimental puisque je ne possède pas de NAS, mais seulement un simulateur de DSM3615xs. Je modifierai/améliorerai ce guide au fur et à mesure que j'aurai des retours des utilisateurs. Pour le moment ce sont des *pistes* qu'il faudra explorer.

# Installation de Node

On va installer le paquet **Debian Chroot** depuis https://synocommunity.com/ en utilisant le gestionnaire de package.

Pour cela, on se rend dans l'interface Synology, puis dans **Centre de Paquets > Paramètres**.
* Dans l'onglet **Général**, sélectionner **N'importe quel éditeur** pour **Autoriser l'installation de paquets publiés par:**.
* Dans l'onglet **Sources de paquet**, cliquer sur le bouton **Ajouter**, puis mettre **"SynoCommunity"** pour le nom et http://packages.synocommunity.com/ pour l'emplacement

On cliquer sur *OK* pour fermer les paramètres puis sur le bouton **Actualiser**. Maintenant, se rendre dans l'onglet vertical **Communauté** et chercher le paquet **Debian Chroot** qu'on installe.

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
 # fr_FR.UTF-8 UTF-8
# default locale fr_FR.UTF-8

Une fois tout à jour, on installe [nvm](https://github.com/creationix/nvm/) : 
```bash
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
nano .bashrc
```
Puis on y ajouter les deux lignes ci-dessous : 
> export NVM_DIR="$HOME/.nvm"
> [ -s "$NVM_DIR/nvm.sh" ] && . "$NVM_DIR/nvm.sh"

On enregistre (CTRL-X puis 'Y').

