# Installation d'Eclipse

Avant d'installer Eclipse :

`sudo apt-get update`

Puis on installe Eclipse et le support du C/C++ : 

`sudo apt-get install eclipse eclipse-cdt`



# Installation du plugin RSE (Remote System Explorer)

Remote System Explorer est un plugin d'Eclipse offre des outils qui permettent, entres autres, de se connecter au RPi, d'avoir une console ssh, de gérer les fichier distants grâce à sftp.
***
Cliquer sur "Help" → "Install New Software"
[[https://github.com/Bloub/ProjetDomo/blob/master/img/install_rse_1.png]]

Une nouvelle fenêtre s'ouvre. Dans le champs « Work with », sélectionner `Indigo Update Site - http://download.eclipse.org/releases/indigo/` (ça peut être autre chose que `Indigo` suivant la version d'Eclipse que vous utilisez).

Dans la catégorie « General Purpose Tools », sélectioner `Remote System Explorer End-User Runtime` et `Remote System Explorer User Actions`.
[[https://github.com/Bloub/ProjetDomo/blob/master/img/install_rse_2.png]]

« Next », acceptez les conditions, « Finish », et redémarrez Eclipse.

Pour voir comment utiliser RSE, vous pouvez aller voir [ici](https://github.com/Bloub/ProjetDomo/wiki/Utilisation-d'Eclipse#se-connecter-au-rpi).