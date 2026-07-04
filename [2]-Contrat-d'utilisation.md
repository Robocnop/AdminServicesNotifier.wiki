## [✅] A respecter

Ce projet est publié sous la licence GNU General Public License version 3 (GPLv3). Cette licence garantit plusieurs libertés importantes pour tous les utilisateurs, et je tiens à ce que ces principes soient respectés. Voici ce que cela signifie pour vous :

Vous êtes libre d'utiliser ce projet comme bon vous semble.
Vous avez accès au code source, ce qui vous permet de l'étudier, de l'améliorer ou de l'adapter à vos propres besoins.
Vous pouvez partager ce projet, que ce soit la version originale ou une version modifiée, mais il y a une condition importante : si vous publiez une version modifiée, je vous demande de me créditer en tant que créateur original du projet et de remettre la même licence sur la version modifiée.

Cela signifie que si vous décidez d'apporter vos propres modifications et de les redistribuer, vous devez mentionner mon travail et me reconnaître comme la personne ayant initié ce projet. Cela respecte l'esprit du logiciel libre tout en valorisant les efforts qui ont été investis.

Pour plus de détails, vous pouvez consulter le texte complet de la licence ici : [GNU GPL v3](https://github.com/Robocnop/AdminServicesNotifier/blob/main/LICENSE)

Merci de respecter ces principes afin de contribuer à une communauté de partage ouverte et respectueuse ! 😊

## [⚠️] Attention

Les anciennes versions (1.x) du plugin possédaient un webhook intégré par les développeurs afin de recevoir des données analytiques (**par qui est utilisé le plugin**).

**Depuis les versions 2.x, ce webhook analytique a été retiré** : le plugin n'envoie plus aucune donnée aux développeurs. Les seuls webhooks utilisés sont ceux que **vous** configurez dans votre `config.json`. La seule requête externe est la vérification de mise à jour vers l'API GitHub (désactivable via `CheckForUpdates: false`).