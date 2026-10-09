## [❓] Questions fréquentes

**Q : Le plugin affiche « version plus récente disponible » dans la console, que faire ?**
R : Téléchargez la dernière version sur la [page Releases](https://github.com/Robocnop/AdminServicesNotifier/releases), remplacez le `.dll` dans votre dossier plugins et redémarrez. Votre `config.json` sera migré automatiquement, vos webhooks sont conservés.

**Q : Dois-je refaire ma config après une mise à jour ?**
R : Non. Depuis la v2.2.0, la config est migrée automatiquement : les nouveaux champs sont ajoutés avec leurs valeurs par défaut et vos réglages existants sont conservés.

**Q : C'est quoi le mode Silent ?**
R : Une prise de service invisible pour les joueurs : l'admin n'apparaît pas dans le `/a` des joueurs et aucune annonce n'est faite dans le chat. Les autres admins le voient quand même (mention *(silencieux)*) et la prise de service est loggée sur Discord.

**Q : Les logs Discord ne fonctionnent pas.**
R : Vérifiez que vos URLs de webhook dans `config.json` commencent bien par `https://` et ne sont pas restées sur `URL_ICI`. Un message dans la console au démarrage vous avertit si aucun webhook n'est configuré.

**Q : La pop-up à la connexion me dérange, je peux la désactiver ?**
R : Oui, mettez `OpenPanelOnSpawn` sur `false` dans la config. Vous pourrez toujours prendre votre service avec `/sa`, le menu interaction ou le menu admin.

**Q : Un admin a fermé la pop-up avec Échap et ne peut plus prendre son service ?**
R : Corrigé depuis la v2.2.0 — le verrou se libère automatiquement après 2 minutes maximum. Utilisez simplement `/sa` pour rouvrir le panneau.

**Q : Le serveur n'a pas accès à Internet, le plugin fonctionne-t-il ?**
R : Oui. La vérification de mise à jour échoue silencieusement (simple message en console) et n'affecte pas le reste du plugin. Vous pouvez la désactiver avec `CheckForUpdates: false`.

**Q : Le plugin ne se charge plus après une mise à jour de Nova-Life.**
R : Vérifiez d'abord que vous avez la dernière version du plugin **et** de ModKit / AAMenu. Si le problème persiste, ouvrez une issue avec le log de la console du serveur.

**Q : J'ai trouvé un bug / j'ai une idée d'amélioration.**
R : Ouvrez une [issue sur GitHub](https://github.com/Robocnop/AdminServicesNotifier/issues), ou proposez directement une pull request.
