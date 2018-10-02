Le programme ne fonctionne pas ? Alors, voici les problèmes les plus courants.
   
**Et si malgré tout tu ne trouves pas la réponse**, tu peux [ouvrir un issue](https://github.com/Aymkdn/assistant-plugins/issues) et je t'aiderai.

Tu peux aussi venir sur le tchat à cette adresse : https://gitter.im/assistant-plugins/Lobby

## Sommaire
 
1) [J'ai tout bien installé, mais ça ne fonctionne pas...](https://github.com/Aymkdn/assistant-plugins/wiki/Questions-Fr%C3%A9quentes#1-jai-tout-bien-install%C3%A9-mais-%C3%A7a-ne-fonctionne-pas) 
2) [`[Error: Cannot find module 'request-promise-native'] code: 'MODULE_NOT_FOUND'`](https://github.com/Aymkdn/assistant-plugins/wiki/Questions-Fr%C3%A9quentes#2-error-cannot-find-module-request-promise-native-code-module_not_found)
3) [La freebox s'éteint quand je lui passe une commande](https://github.com/Aymkdn/assistant-plugins/wiki/Questions-Fr%C3%A9quentes#3-la-freebox-s%C3%A9teint-quand-je-lui-passe-une-commande)
4) [`Error: Server responded with a non-101 status: 401 Unauthorized`](https://github.com/Aymkdn/assistant-plugins/wiki/Questions-Fr%C3%A9quentes#4-error-server-responded-with-a-non-101-status-401-unauthorized)
5) [Puis-je installer le programme sur mon téléphone Android ?](https://github.com/Aymkdn/assistant-plugins/wiki/Questions-Fr%C3%A9quentes#5-puis-je-installer-le-programme-sur-mon-t%C3%A9l%C3%A9phone-android-)
6) [Puis-je installer le programme sur mon Freebox Server ?](https://github.com/Aymkdn/assistant-plugins/wiki/Questions-Fr%C3%A9quentes#6-puis-je-installer-le-programme-sur-mon-freebox-server-)
7) [Est-ce que `assistant-freebox` fonctionne avec la Freebox 4k ?](https://github.com/Aymkdn/assistant-plugins/wiki/Questions-Fr%C3%A9quentes#7-est-ce-que-assistant-freebox-fonctionne-avec-la-freebox-4k-)
8) [J'ai un Synology et le programme ne se relance pas au démarrage](https://github.com/Aymkdn/assistant-plugins/wiki/Questions-Fr%C3%A9quentes#8-jai-un-synology-et-le-programme-ne-se-relance-pas-au-d%C3%A9marrage)
9) [J'ai un VPN et `assistant-freebox` ne fonctionne pas quand je l'active](https://github.com/Aymkdn/assistant-plugins/wiki/Questions-Fr%C3%A9quentes#9-jai-un-vpn-et-assistant-freebox-ne-fonctionne-pas-quand-je-lactive)
10) ["Action failure message: Account has not been used for over a month."](https://github.com/Aymkdn/assistant-plugins/wiki/Questions-Fr%C3%A9quentes#10-action-failure-message-account-has-not-been-used-for-over-a-month)
11) [La console retourne l'erreur : `code: ´ECONNRESET’, errno : ´ECONNRESET´`](https://github.com/Aymkdn/assistant-plugins/wiki/Questions-Fr%C3%A9quentes#11-la-console-retourne-lerreur--code-econnreset-errno--econnreset)

### 1) J'ai tout bien installé, mais ça ne fonctionne pas...

Commence par regarder ce qu'indique ta console car les messages d'erreurs y seront indiqués. Par exemple, ci-dessous, tu peux voir que le plugin `assistant-notifier` n'a pas été configuré :

![erreur](https://user-images.githubusercontent.com/946315/34379196-57a6bcb2-eafa-11e7-9ccf-0887bf124c2e.png)

Si la console n'affiche aucune erreur, alors va sur https://www.pushbullet.com/#following/ puis dans le canal **IFTTT**. Tu devrais y voir ce genre de bulles : 

![pushbullet](https://user-images.githubusercontent.com/946315/34379350-20c4fd0c-eafb-11e7-9d33-b22a28924fec.png)

Si tu ne vois pas ces bulles, c'est que la communication entre IFTTT et Pushbullet ne se fait pas correctement. Dans ce cas, tu peux commencer par aller sur https://ifttt.com/activity pour regarder si tu as des erreurs.  
Une applet qui fonctionne correctement ressemble à ça :   
![appletok](https://user-images.githubusercontent.com/946315/34379461-a5ee079e-eafb-11e7-842d-fe0b578ead32.PNG)

Et une applet qui fonctionne mal ressemble à ça :  
![appletfailed](https://user-images.githubusercontent.com/946315/34379500-cef25c58-eafb-11e7-92f2-f546f829e354.png)

Dans ce second cas, il est probable que la connexion entre IFTTT et Pushbullet se soit mal passée. Tu peux te rendre sur https://ifttt.com/services/pushbullet/settings puis cliquer sur **Edit** pour approuver une nouvelle fois. Tu peux aussi tenter de **Disconnect** le service puis le réactiver.

Si l'applet fonctionne correctement, et que tu vois bien les messages dans le canal IFTTT de Pushbullet, alors le soucis vient de ton ordinateur / réseau. Il faut alors regarder du côté des firewall / antivirus qui pourraient bloquer le programme.

**Attention** : ne pas garder la page https://www.pushbullet.com/#following/ ouverte, sinon les commandes ne seront pas transmises au programme.

### 2) `[Error: Cannot find module 'request-promise-native'] code: 'MODULE_NOT_FOUND'`

Si tu as cette erreur, c'est probablement que tu utilises un RaspberryPi, un Synology ou un système Linux similaire. 
Pour le résoudre, dans le répertoire d'assistant-plugins, tu peux taper : 
```
npm install request-promise-native
```

Cette commande va installer le paquet manquant. Le programme devrait ensuite se lancer normalement.

### 3) La freebox s'éteint quand je lui passe une commande

Si la Freebox s'éteint lorsque tu demandes de changer de chaine ou autre commande, alors : 
  1. Vérifier que Air Media est bien activé, comme indiqué dans [la documentation de l'assistant-freebox](https://aymkdn.github.io/assistant-plugins/?plugin=freebox)  
  2. Si le problème persiste, ajouter le paramètre `check_player_on` à `false` dans le fichier `configuration.json` (comme expliqué [dans la documentation](https://aymkdn.github.io/assistant-plugins/?plugin=freebox)). La section concernant la Freebox dans le fichier `configuration.json` ressemblera alors à : 
  ```javascript
    "freebox": {
      "code_telecommande": "123456789",
      "search_path": "/Disque dur/Vidéos/",
      "use_Mon_Bouquet": false,
      "box_to_control": "hd1",
      "app_token": "fbii+YS9sGaByQb7Jx5GE3avpDbVbaJK7SMFkX+63PZKGj0+MUM7QpKaskd0Cu1X",
      "check_player_on": false
    }
  ```

### 4) `Error: Server responded with a non-101 status: 401 Unauthorized`

Si lors du lancement tu obtiens ce genre de message : 
![401](https://user-images.githubusercontent.com/946315/34378543-8f84ffee-eaf6-11e7-95e3-8c027ae28d21.png)

Alors cela signifie que ton `pushbullet_token` dans le fichier `configuration.json` est incorrect.

### 5) Puis-je installer le programme sur mon téléphone Android ?

En théorie ça devrait être possible. Par contre ça ne serait pas simple à installer et peut avoir un impact négatif sur ta batterie... Si tu veux quand même tenter, tu peux regarder ce [*thread*](https://stackoverflow.com/questions/36632649/running-node-js-on-android) sur comment installer Node sur Android, puis tu devras te débrouiller tout seul !

### 6) Puis-je installer le programme sur mon Freebox Server ?

Non... Le Freebox Server est complétement verrouillé par Free ; il n'est donc pas possible d'y installer `assistant-plugins`.

### 7) Est-ce que `assistant-freebox` fonctionne avec la Freebox 4k ?

Non, seulement avec la Freebox Révolution (et possible compatibilité avec la Freebox v5 selon si je reçois assez de demandes pour m'y pencher dessus).

### 8) J'ai un Synology et le programme ne se relance pas au démarrage

Pour les Syno, il semble qu'il faille bidouiller un peu plus pour que le programme se relance au démarrage. Voir quelques liens : 
* https://www.google.fr/search?q=Synology+startup+node+script
* https://developer.synology.com/developer-guide/integrate_dsm/run_with_system_boot.html
* https://github.com/Aymkdn/assistant-plugins/issues/49

### 9) J'ai un VPN et `assistant-freebox` ne fonctionne pas quand je l'active

Si tu utilises un VPN, alors tu dois ajouter le paramètre `player_ip` comme expliqué dans [la documentation](https://aymkdn.github.io/assistant-plugins/?plugin=freebox#param-tre-player_ip-).

### 10) "Action failure message: Account has not been used for over a month."

Comme expliqué [dans ce sujet](https://github.com/Aymkdn/assistant-plugins/issues/111), il semblerait qu'installer l'application Pushbullet sur son téléphone soit suffisant pour éviter que Pushbullet désactive votre compte tous les mois pour inactivité.

### 11) La console retourne l'erreur : `code: ´ECONNRESET’, errno : ´ECONNRESET´`

Si tu as l'anti-virus *Avast* d'installé, essaie de le supprimer car il semble être à l'origine de ce problème. Windows 10 intègre déjà un anti-virus gratuit et performant, aucun autre anti-virus n'est donc nécessaire ([source](https://www.phonandroid.com/meilleurs-antivirus-windows-defender-protege-aussi-bien-votre-pc-avast-ou-norton.html)).