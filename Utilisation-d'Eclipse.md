# Créer un nouveau projet

Dans Eclipse, "File" -> "New" -> "C++ Project"

Dans la fenêtre qui s'ouvre, à "Project type", choisir "Executable" -> "Hello World C++ Project" ; et dans "Toolchains", choisir "Cross GCC".

A la page suivante, laisser les choix par défaut.

"Cross compiler prefix": "arm-linux-gnueabihf-" (sans les guillemets et le "-" n'est pas une faute de frappe) "Cross compiler path" : "/home/rpi/outils_raspberry/tools/arm-bcm2708/gcc-linaro-arm-linux-gnueabihf-raspbian/bin"

"Finish" et le nouveau projet est créé.


# Paramétrer le nouveau projet

Clique droit sur le projet -> "Properties"

"C/C++ General" -> "Paths and Symbols"
Choisir "[All configurations]" dans la boite "Configuration"

Dans l'onglet "Includes" :
