# Installation du RPi

Copiez l'image sur une carte SD, sous Windows [Win32 Disk Imager](https://sourceforge.net/projects/win32diskimager/) permet de faire cette opération facilement. 
Après avoir inséré la carte SD dans l'ordinateur, dans la partie "Image File" allez chercher l'image à copier "image_sd.img" ; dans "Device", chercher la lettre de la carte SD.

###Attention !!!###
Cette opération effacera tout ce qu'il y a sur le disque. 
Il faut donc bien faire attention à choisir la carte SD et pas un autre disque ! 

Enfin il ne reste plus qu'à cliquer sur "Copy" et attendre.

Une fois l'opération terminée, insérez la carte SD dans le RPi, y branchez le dongle wifi et l'alimenter. Un nouveau réseau wifi devrai être disponible ("RaspiFi")


# Installation de la machine virtuelle

La VM a été faite avec VirtualBox que vous télécharger [ici](https://www.virtualbox.org/wiki/Downloads).

Une fois VirtualBox lancé, cliquer sur « Fichier » → « Importer un appareil virtuel... ».
Dans la fenêtre qui s'ouvre, aller chercher le fichier « Lubuntu.ova » (que vous pouvez le télécharger [ici](https://www.dropbox.com/s/k12qoxe21kgc0fe/Lubuntu.ova?dl=0) puis « Suivant ».
La machine devrai fonctionner sans problème en laissant les paramètres tels quels. Cliquer sur « Importer » et l'importation de la machine commencera.

Une fois l'importation fine, la machine virtuelle sera dans la liste, il ne reste plus qu'à double-cliquer dessus pour la lancer et attendre qu'elle finisse de démarrer.

Le nom d'utilisateur est `rpi` et le mot de passe `1234`.

Raccourcis VirtualBox :
Au démarrage de la machine ou si vous cliquer dans la fenêtre de la machine virtuelle, la sourie sera "capturée" par la machine.
« Ctrl droit » pour libérer la sourie de la machine virtuelle.
« Ctrl droit » + « F » pour passer du mode fenêtré au mode plein écran et inversement.

