# Créer un nouveau projet

Dans Eclipse, "File" -> "New" -> "C++ Project"

Dans la fenêtre qui s'ouvre, à "Project type", choisir "Executable" -> "Hello World C++ Project" ; et dans "Toolchains", choisir "Cross GCC".

A la page suivante, laisser les choix par défaut.

"Cross compiler prefix": "arm-linux-gnueabihf-" (sans les guillemets et le "-" n'est pas une faute de frappe) "Cross compiler path" : "/home/rpi/outils_raspberry/tools/arm-bcm2708/gcc-linaro-arm-linux-gnueabihf-raspbian/bin"

"Finish" et le nouveau projet est créé.


# Paramétrer le nouveau projet

Clique droit sur le projet -> "Properties"

Dans le bandeau à gauche, "C/C++ General" -> "Paths and Symbols"
Choisir "[All configurations]" dans la boite "Configuration"

Dans l'onglet "Includes" :
"Add", dans "Directory" : "/home/rpi/outils_raspberry/wiringPi/include"

Dans l'onglet "Library Paths" :
"Add", dans "Directory" : "/home/rpi/outils_raspberry/wiringPi/lib"


De nouveau dans le bandeau à gauche, "C/C++ Build" -> "Settings"
Onglet "Tool Settings", "Cross G++ Linker" -> Miscellaneous"
Dans "Linker flags", ajouter "-l:libwiringPi.so.2.32"  

!!! Attention !!! 
La version de wiringPi peut avoir changé depuis l'écriture de ces lignes, la fin du nom de ce fichier peut donc être à changer. Pour vérifier et savoir quel numéro mettre, vous pouvez voir le fichier dans "/home/pi/outils_raspberry/lib".