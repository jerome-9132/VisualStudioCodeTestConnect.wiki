## Comment essayer le projet ?

### Prérequis :
Il vous faut connaître les commandes de bases des shells Linux ou du powershell Windows
(cd, ls, ...)

### 1. Installer git
* Windows : chercher l'installateur sur internet
* Linux (Debian/Ubuntu/Mint) : `sudo apt-get install git-all`

### 2. Cloner le repository sur votre machine : 
`git clone https://github.com/jerome-9132/GraduationWork.git`  
Un tutoriel est disponible à cette adresse : https://git-scm.com/book/en/v2/Git-Basics-Getting-a-Git-Repository
 
### 3. Installer node.js :
* Windows : chercher l'installateur sur internet
* Linux (Debian/Ubuntu/Mint) : `sudo apt install nodejs-legacy`

### 4. Installer npm :
* Windows : npm devrait avoir été installé avec le précédent installateur.
* Linux (Debian/Ubuntu/Mint) : `sudo apt install npm`

### 5. Ouvrir une console/terminal et aller jusqu'à la racine du clone du repository.
Vous avez défini la localisation de la racine du repository _**au point 2**_.  
Sur windows utiliser Powershell plutôt que le prompt.

### 6. Installer electron via npm (node.js) :
Dans la console/terminal _**(ouverte au point 5)**_ taper au choix :
* (Pour installer en tant que dependance du projet) `npm install electron --save-dev`  
 	OU
* (Pour installer globalement sur la machine - ajouter au path) `sudo npm install electron -g`

### 7. Installer les modules nécessaires au programme :
Dans la console/terminal _**(ouverte au point 5)**_ taper  `npm install`

### 8. Lancer l'application :
Dans la console/terminal _**(ouverte au point 5)**_ taper  `npm start`
