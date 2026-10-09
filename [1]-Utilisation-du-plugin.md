## [⬇️] Téléchargement du plugin et installation sur votre serveur

Tout d'abord, pour l'installer, téléchargez le fichier [AdminServicesNotifier.dll](https://github.com/Robocnop/AdminServicesNotifier/releases) de la dernière version du plugin.

Ensuite, mettez-le dans votre dossier plugins et le tour est joué !
>**Important:**
> N'oubliez pas de télécharger les 2 dépendances de ModKit (AAMenu.dll, ModKit.dll). Pour les télécharger, veuillez [cliquer ici](https://github.com/emilenkz/NovaLife_ModKit-Releases/releases).

>**Astuce (depuis la v2.2.0):**
> Au démarrage du serveur, le plugin vérifie automatiquement si une version plus récente est disponible sur GitHub. Si c'est le cas, un avertissement s'affiche dans la console avec le lien de téléchargement.

## [⌨️] Commandes

| Commande | Description | Accès |
|---|---|---|
| `/sa` | Prendre ou quitter le service admin (ouvre le panneau de confirmation) | Admins |
| `/a` | Voir la liste des admins actuellement en service | Tous ou staff selon la config |

## [✔️] Options en jeu

En jeu, vous disposerez de plusieurs options. Voici ces options :

**Pop-up Service admin (Connexion serveur)**

<img src="https://github.com/Robocnop/AdminServicesNotifier/blob/main/Images/Capture%20d'%C3%A9cran%202024-09-14%20210923.png">

>**Infos:**
> Cette pop-up apparaît quand un admin se connecte au serveur (désactivable via `OpenPanelOnSpawn` dans la config). Elle lui propose de prendre son service :
> * **Oui (Visible)** : la prise de service est annoncée à tout le serveur.
> * **Oui (Mode Silent)** 🕵️ : l'admin est en service mais **invisible dans le `/a` pour les joueurs**. Seuls les autres admins le voient (avec la mention *(silencieux)*), et la prise de service est quand même loggée sur Discord.
> * **Non** : rien ne se passe.
>
> Exemple d'annonce :
>
> <img src="https://github.com/Robocnop/AdminServicesNotifier/blob/main/Images/Capture%20d'%C3%A9cran%202024-09-14%20211348.png">
>
> <i>Le plugin affiche le nom de compte de l'Admin afin de ne pas révéler son personnage en jeu</i>

**Se mettre admin via le menu interaction**

<img src="https://github.com/Robocnop/AdminServicesNotifier/blob/main/Images/Capture%20d'%C3%A9cran%202025-01-08%20142951.png">

>**Infos:**
> Cette interaction, qui se trouve dans le menu interaction, vous permet — si vous avez refusé la pop-up à la connexion — de prendre votre service plus tard et de l'annoncer au serveur.
>
> Les joueurs non-admin reçoivent ce message :
>
> <img src="https://github.com/Robocnop/AdminServicesNotifier/blob/main/Images/Capture%20d'%C3%A9cran%202025-01-08%20143829.png">

**Onglet AdminServicesNotifier dans "Administration"**

Enfin, un onglet dédié au plugin se trouve dans Menu → Administration → AdminServicesNotifier

<img src="https://github.com/Robocnop/AdminServicesNotifier/blob/main/Images/Capture%20d'%C3%A9cran%202024-09-14%20211324.png">

## [🐕] Watchdog Anti-Bypass

Le plugin surveille toutes les 5 secondes l'état de service de chaque admin connecté. Si un admin force son état de service **sans passer par le plugin** (autre plugin, commande native, etc.), le watchdog :

1. Détecte l'incohérence et attend 1 seconde pour re-vérifier (évite les faux positifs) ;
2. Rétablit l'état précédent de l'admin ;
3. Lui réaffiche le panneau de confirmation pour officialiser sa prise de service ;
4. Log l'événement en console (`Bypass detecte pour ...`).

Résultat : **aucune prise de service ne peut échapper aux logs Discord**.

## [⚙️] Configuration JSON

La config se trouve dans `Plugins/AdminServicesNotifier/config.json`. (Le dossier est généré au lancement du serveur si `AdminServicesNotifier.dll` se trouve dans votre dossier plugins.)

Voici la config générée par défaut (v2.3.0) :

```json
{
  "ConfigVersion": "2.3.0",
  "AdminLoginWebhookUrl": "URL_ICI",
  "AdminUseServiceAdminWebhookUrl": "URL_ICI",
  "AllowPlayerToSeeAdmin": true,
  "OpenPanelOnSpawn": true,
  "CheckForUpdates": true
}
```

| Champ | Description |
|---|---|
| `ConfigVersion` | **Géré automatiquement par le plugin**, ne pas modifier. Permet la migration automatique de la config entre versions (les nouveaux champs sont ajoutés sans perdre vos réglages). |
| `AdminLoginWebhookUrl` | Webhook Discord qui log la **connexion** des admins sur le serveur. Idéal pour un système de quota pour votre équipe. |
| `AdminUseServiceAdminWebhookUrl` | Webhook Discord qui log les **prises / fins de service** (avec nom RP, SteamID, durée de session, mode silent, et déconnexions en service). |
| `AllowPlayerToSeeAdmin` | `true` : tout le monde peut utiliser `/a`. `false` : réservé au staff. |
| `OpenPanelOnSpawn` | `true` : la pop-up de prise de service s'ouvre automatiquement à la connexion d'un admin. `false` : l'admin devra utiliser `/sa`, le menu interaction ou le menu admin. |
| `CheckForUpdates` | `true` : vérifie au démarrage si une nouvelle version est disponible sur GitHub. |

Remplacez simplement `URL_ICI` par vos liens webhook Discord. Si un webhook reste sur `URL_ICI` ou est vide, les logs Discord correspondants sont simplement désactivés (le plugin fonctionne quand même).

>**Note:**
> Lors d'une mise à jour du plugin, **ne supprimez pas votre config** : elle est migrée automatiquement au premier démarrage (les nouveaux champs apparaissent tout seuls, vos webhooks sont conservés).

## [🔚] Note de fin

Voilà, le plugin est enfin prêt et configuré ! Si vous avez des questions, n'hésitez pas à aller consulter la section **Q&A** d'abord avant de me ping sur Discord. Merci ;)
