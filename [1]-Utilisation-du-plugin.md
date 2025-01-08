## [⬇️] Téléchargement du plugin et installation sur votre serveur

Tout d'abord, pour l'installer, télécharger le fichier [AdminServicesNotifier.dll](https://github.com/Robocnop/AdminServicesNotifier/releases) de la dernière version du plugin. 

Ensuite, mettez le dans votre dossier plugins et le tour est joué !
>**Important:**
> N'oubliez pas de télécharger les 2 dépendances de modkit (AAMenu.dll, Modkit.dll). Pour les télécharger, veuillez [Cliquez ici](https://github.com/Aarnow/NovaLife_ModKit-Releases/releases).

## [✔️] Options en jeu

En jeu, vous disposerez de plusieurs options. Voici ses options:

**Pop-up Service admin (Connexion serveur)**

<img src="https://github.com/Robocnop/AdminServicesNotifier/blob/main/Images/Capture%20d'%C3%A9cran%202024-09-14%20210923.png">

>**Infos:**
> Cette pop-up apparaîtra quand le joueur admin se connectera au serveur, elle lui demandera si il veut devenir admin. Cette requête annoncera au serveur en jeu si l'admin a appuyé sur oui.
> 
> Exemple:
>
>
> <img src="https://github.com/Robocnop/AdminServicesNotifier/blob/main/Images/Capture%20d'%C3%A9cran%202024-09-14%20211348.png">
>
> <i>Plugin affiche le pseudo steam de l'Admin afin de ne pas révéler son personnage en jeu</i>

**Ce mettre admin via le menu interaction**

<img src="https://github.com/Robocnop/AdminServicesNotifier/blob/main/Images/Capture%20d'%C3%A9cran%202025-01-08%20142951.png">

>**Infos:**
> Cette interaction qui se trouve dans le menu interaction vous permettra plus tard, si vous avez refusé la pop-up quand vous vous connectez, de vous mettre admin et de en même temps l'annoncer au serveur.
>
> L'utilité de cette interaction est de 1, de permettre de prendre votre service admin et de en même temps l'annoncer, et de 2, un moyen de loger les prises de service admin du joueur. (Plus d'infos dans la catégorie <i>[⚙️] Configuration JSON</i>)
>
> Évidemment, pas de panique, les joueurs non-admin reçoivent ce message:
>
> <img src="https://github.com/Robocnop/AdminServicesNotifier/blob/main/Images/Capture%20d'%C3%A9cran%202025-01-08%20143829.png">

**Onglet AdminServicesNotifier dans "Administartion"**

Enfin, un onglet dédié au plugin ce trouvera dans Menu->Administration->AdminServicesNotifier

<img src="https://github.com/Robocnop/AdminServicesNotifier/blob/main/Images/Capture%20d'%C3%A9cran%202024-09-14%20211324.png">

>**Infos:**
> Comme vous l'auriez compris, ces 2 boutons envoient une annonce selon ce que vous avez choisi. De plus, il vous retire ou ajoute votre service admin.
> Ces 2 boutons comportent aussi une section dans <i>[⚙️] Configuration JSON</i>.


## [⚙️] Configuration JSON

Le plugin dispose d'une config en **.JSON** qui est modifiable selon vos envies.
Je vais parcourir avec vous cette config.

<img src="https://github.com/Robocnop/AdminServicesNotifier/blob/main/Images/Capture%20d%E2%80%99%C3%A9cran%202025-01-08%20145130.png">

Tout d'abord, cette config se trouve dans le dossier plugin->AdminServicesNotifier. (Le dossier AdminServicesNotifier sera généré lors du lancement du serveur si le fichier **AdminServicesNotifier.dll** se trouve dans votre dossier plugin)

Ensuite, une fois générée, la config dispose de base de 3 choses :

**Les crédits**
 
<i>Des développeurs du plugin</i>

-> Image explicative

<img src="https://github.com/Robocnop/AdminServicesNotifier/blob/main/Images/Capture%20d'%C3%A9cran%202025-01-06%20200116.png">

<i>Seul les admins voient ce message<i>


***


**Le webhook qui va log la connexion des admins sur le serveur**

<i>Ce webhook est idéal afin de pouvoir mettre en place un système de quota pour votre équipe de modérateur / Admin</i>


***


**Le webhook qui va log quand un admin a activé son service admin avec les Onglets/Intéraction/Pop-up du plugin**

<i>Ce webhook est idéal afin de pouvoir mettre en place un système de quota pour votre équipe de modérateur / Admin</i>


***


Vous n'avez plus besoin que de mettre votre lien webhook à la place des liens déjà générés de base et de configurer par **TRUE** ou **FALSE** la créditation des développeurs. (True = activé | False = désactivé)

## [🔚] Note de fin

Voilà, le plugin est enfin prêt et configuré ! Si vous avez des questions, n'hésitez pas à aller consulter la section **Q&A** d'abord avant de me ping sur Discord. Merci ;)