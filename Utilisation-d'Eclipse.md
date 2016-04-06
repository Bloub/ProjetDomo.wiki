# Créer un nouveau projet

Dans Eclipse, "File" -> "New" -> "C++ Project"

Dans la fenêtre qui s'ouvre, à "Project type", choisir "Executable" -> "Hello World C++ Project" ; et dans "Toolchains", choisir "Cross GCC".

A la page suivante, laisser les choix par défaut.

"Cross compiler prefix": `arm-linux-gnueabihf-` (sans les guillemets et le "-" n'est pas une faute de frappe) "Cross compiler path" : `/home/rpi/outils_raspberry/tools/arm-bcm2708/gcc-linaro-arm-linux-gnueabihf-raspbian/bin`

"Finish" et le nouveau projet est créé.


# Paramétrer un projet pour utiliser wiringPi

Clique droit sur le projet -> "Properties"

Dans le bandeau à gauche, "C/C++ General" -> "Paths and Symbols"
Choisir "[All configurations]" dans la boite "Configuration"

Dans l'onglet "Includes" :
"Add", dans "Directory" : `/home/rpi/outils_raspberry/wiringPi/include`

Dans l'onglet "Library Paths" :
"Add", dans "Directory" : `/home/rpi/outils_raspberry/wiringPi/lib`


De nouveau dans le bandeau à gauche, "C/C++ Build" -> "Settings"
Onglet "Tool Settings", "Cross G++ Linker" -> Miscellaneous"
Dans "Linker flags", ajouter `-l:libwiringPi.so.2.32`

!!! Attention !!!
La version de wiringPi peut avoir changé depuis l'écriture de ces lignes, la fin du nom de ce fichier peut donc être à changer. Pour vérifier et savoir quel numéro mettre, vous pouvez voir le fichier dans `/home/pi/outils_raspberry/lib`.


# Se connecter au RPi
## Créer une connexion avec RSE

Dans le bandeau du haut, « Windows » → « Show View » → « Other ». 
[[https://github.com/Bloub/ProjetDomo/blob/master/img/connexion_vue_1.png]]

Dans « Remote Systems » → Remote Systems »
[[https://github.com/Bloub/ProjetDomo/blob/master/img/connexion_vue_2.png]]

Cela va ouvrir un nouvel onglet dans la partie du bas.
Clique droit → « New Connection »

Dans la fenêtre qui s'ouvre, choisir « Linux » puis « Next ».

Dans « Host name », entrez l'adresse IP du Rpi ('192.168.4.1').
« Connection name » permet d'associer un nom à cette connexion.
[[https://github.com/Bloub/ProjetDomo/blob/master/img/connexion_1.png]]

Choisir « ssh.files » → « Next »,
« processes.shell.linux » → « Next »,
« ssh.shells » → «Finish»
[[https://github.com/Bloub/ProjetDomo/blob/master/img/connexion_vue_2.png]]
[[https://github.com/Bloub/ProjetDomo/blob/master/img/connexion_vue_3.png]]
[[https://github.com/Bloub/ProjetDomo/blob/master/img/connexion_vue_4.png]]


Sur la nouvelle connexion qui est apparue, clique droit → « Connect »
Entrez le nom d'utilisateur et le mot de passe (`pi` et `raspberry`).
Maintenant dans « Sftp Files » → « My Home », le contenu du dossier « /home/pi » devrait être affiché.
[[https://github.com/Bloub/ProjetDomo/blob/master/img/connexion_5.png]]


## Création d'une clé RSA

Afin d'éviter d'avoir besoin de retaper le mot de passe lors de la connexion au RPi, nous allons générer une clef RSA.

Dans une console, écrire les commandes suivantes :

`ssh-keygen`
(laisser les champs vide, juste taper « Entrer » pour passer à la suite).
`ssh-copy-id pi@adresseIP`	
(renseigner le mot de passe utilisateur du Rpi - « raspberry » - quand il est demandé)

[[https://github.com/Bloub/ProjetDomo/blob/master/img/rsa.png]]


# Paramétrer un projet por automatiser l'envoi de l'exécutable

Dans cette section, nous allons voir comment faire pour automatiser le transfert de l’exécutable vers le RPi à la fin du build.

***

Dans le propriétés du projet, "C/C++ Build" -> "Settings" -> onglet "Build Steps"

Dans cet onglet, on peut demander à Eclipse d'exécuter des commande personnalisées avant et après le build.

Dans "Post-build steps" , "Command" entrer 
`scp ${ProjName} pi@adresseIP:${ProjName}` Remplacer "adresseIP" par l'adresse IP du RPi

${ProjName} est une variable d’environnement d'Eclipse, il s'agit d'une string qui contient le nom du projet. On peut donc utiliser cette commande pour tous les projets sans avoir besoin de modifier le nom.