# DAx RIDE — Notice utilisateur

Ce guide décrit la version **1.2.3** de DAx RIDE pour Windows. Les fonctions décrites correspondent aux affectations actuelles de l’application ; elles peuvent différer de celles utilisées dans Zwift.

**[Télécharger la dernière version](https://github.com/DAxWatts/DAxRide/releases/latest)** · [Signaler un problème](https://github.com/DAxWatts/DAxRide/issues)

## 1. Installer et lancer

1. Sur la page de téléchargement, ouvrir **Assets** et télécharger **`DAxRIDE-Setup-x.y.z.zip`**.
2. Vérifier la présence de **.NET 10 Desktop Runtime** et de **Microsoft Edge WebView2 Runtime** sur le PC : [installer .NET Desktop Runtime](https://dotnet.microsoft.com/download/dotnet/10.0) · [installer WebView2 Runtime](https://developer.microsoft.com/microsoft-edge/webview2/).
3. Extraire entièrement l’archive dans un dossier. Ne pas déplacer seulement l’exécutable.
4. Lancer **`DAxRIDE-Setup.exe`**, puis cliquer sur **Installer / mettre à jour**.
5. Ouvrir DAx RIDE depuis le raccourci Bureau ou le menu Démarrer.

**Quel fichier télécharger ?** L’archive `.zip` contient l’application et l’installateur. Le fichier `.sha256` sert à contrôler son intégrité. Les liens **Source code (zip / tar.gz)** générés par GitHub contiennent les documents de ce dépôt public, pas l’installateur ni le code privé de DAx RIDE.

L’application nécessite Windows 10/11. L’installation est personnelle au compte Windows et ne demande pas les droits administrateur. L’installateur actuel n’est pas signé par un certificat d’éditeur.

## 2. Créer son profil et choisir son matériel

À l’accueil, sélectionner ou créer son profil. Dans **Profil**, renseigner le nom, les poids du cycliste et du vélo, puis la **FTP en watts** si elle est connue. Enregistrer et utiliser le profil souhaité.

Dans **Appareils**, choisir le montage réellement utilisé :

| Montage | Réglage et fonctionnement |
| --- | --- |
| Vélo personnel avec cassette et dérailleur | Choisir **Vélo personnel**, puis **Cassette classique**. Les vitesses se passent sur le vélo ; DAx RIDE gère la pente et utilise la vitesse fournie par le trainer. |
| Vélo personnel avec Zwift Cog | Choisir **Vélo personnel**, puis **Cog**. Renseigner les dents du plateau et du pignon physiques. Les manettes contrôlent la transmission virtuelle. |
| Zwift Ride | Choisir **Zwift Ride · 42/14**. Ce préréglage correspond au plateau et au pignon physiques du Ride. |

Cliquer sur **Enregistrer le matériel** après modification. Les rapports virtuels sont distincts des dents physiques : DAx RIDE utilise des plateaux virtuels **48/35** et une cassette virtuelle **12 vitesses, 10–33**.

Les paramètres du profil ne se modifient pas pendant une séance. La FTP sert aux zones et à l’affichage ; elle ne transforme pas le guidage en mode ERG.

## 3. Connecter le trainer et les manettes

1. Activer le Bluetooth du PC, alimenter le trainer et réveiller les manettes en appuyant sur un bouton.
2. Fermer les applications susceptibles de contrôler les mêmes appareils, par exemple Zwift ou Wahoo.
3. Ouvrir **Appareils → Rechercher**, sélectionner le trainer, puis **Connecter la sélection**. Connecter également les commandes détectées.
4. Vérifier les états affichés pour le trainer et les manettes. Les appareils mémorisés peuvent ensuite se reconnecter automatiquement si l’option est activée.

Le trainer et les manettes ont des connexions distinctes : l’un peut être connecté sans que l’autre le soit. Avec une paire de manettes, vérifier les actions des deux côtés. Le nombre de connexions visibles peut dépendre du relais utilisé entre les commandes ; il ne suffit pas à confirmer que tous les boutons fonctionnent.

**Zwift Ride :** si les manettes sont indiquées connectées mais que les boutons cessent de répondre, ouvrir **Profil → Connexion Zwift…** et suivre la connexion proposée pour leur déverrouillage. Une connexion Internet et un compte Zwift sont nécessaires pour cette fonction. Revenir ensuite dans **Appareils** et utiliser **Reconnecter manettes** si nécessaire. Ne pas laisser Zwift contrôler les appareils en parallèle.

Les configurations KICKR CORE, Elite Suito T, Click V2 et Ride ont été testées pendant le développement. Tous les modèles, adaptateurs Bluetooth et firmwares ne sont pas déclarés compatibles.

## 4. Boutons du Zwift Click V2

Ces commandes concernent les boutons physiques du Click V2. Les fonctions de transmission virtuelle sont disponibles en montage Cog/Ride.

| Bouton | Action dans DAx RIDE |
| --- | --- |
| **+** | Passer sur un pignon virtuel plus dur : moins de dents. |
| **−** | Passer sur un pignon virtuel plus facile : plus de dents. |
| **A** | Basculer entre les plateaux virtuels 48 et 35 dents. |
| **Z** | Augmenter la pente de **0,5 %**. |
| **B** | Diminuer la pente de **0,5 %**. |
| **Flèches haut / bas** | Parcourir les éléments de l’interface ou une liste sélectionnée. |
| **Flèche droite** | Aller à l’élément suivant. |
| **Flèche gauche** | Revenir en arrière dans l’interface ; dans la fenêtre principale, revenir au tableau de bord selon la page active. |
| **Y** | Valider le bouton sélectionné ou ouvrir/fermer une liste déroulante. **Y ne change pas les pignons.** |

Pour mettre en pause avec le Click, sélectionner le bouton **Pause** de l’application avec les flèches et valider avec **Y**. Procéder de même pour **Reprendre**.

## 5. Boutons du Zwift Ride

### Manette gauche

| Bouton | Action dans DAx RIDE |
| --- | --- |
| **Flèches** | Naviguer dans les menus et les listes. |
| **Bouton latéral +** | Sélectionner le grand plateau virtuel **48 dents**. |
| **Bouton latéral −** | Sélectionner le petit plateau virtuel **35 dents**. |
| **Ride On gauche** | Diminuer la pente de **0,5 %**. |

### Manette droite

| Bouton | Action dans DAx RIDE |
| --- | --- |
| **A** | Valider l’élément sélectionné. |
| **B** | Retour dans l’interface ou fermeture d’une fenêtre secondaire. Ne termine pas la séance. |
| **Bouton latéral +** | Passer sur un pignon virtuel plus dur. |
| **Bouton latéral −** | Passer sur un pignon virtuel plus facile. |
| **Ride On droit** | Augmenter la pente de **0,5 %**. |
| **Y** | Mettre la séance en **pause**. |
| **Z** | **Reprendre** une séance en pause. |
| **Palettes pousser/tirer** | Aucune action dans cette version. |

**Attention aux différences :** A change le plateau sur Click V2, mais valide sur Ride. B diminue la pente sur Click V2, mais revient en arrière sur Ride. Z augmente la pente sur Click V2, mais reprend la séance sur Ride.

### Règles communes

- Un appui maintenu ne fait pas défiler les rapports en continu : relâcher puis appuyer pour une nouvelle action.
- En **cassette classique**, les changements de rapports virtuels sont désactivés : utiliser le dérailleur physique.
- La pente manuelle est réglable de **−10 % à +20 %**, par pas de **0,5 %**.
- Sur un **parcours GPX actif**, la pente est automatique : les boutons de pente manuelle ne la remplacent pas.
- La navigation des menus agit lorsque DAx RIDE est la fenêtre active. Elle ne pilote pas les menus de YouTube, Netflix ou d’une autre application. Utiliser souris/clavier pour les lecteurs, les champs de saisie et les dialogues Windows.
- Les commandes de transmission et de pente sont aussi accessibles dans l’application.

## 6. Démarrer, mettre en pause et enregistrer

1. Choisir le profil, vérifier le matériel et les connexions.
2. Choisir éventuellement un entraînement ou un parcours **avant** de démarrer.
3. Dans **Rouler** ou **Média**, cliquer sur **Démarrer** (également disponible dans le bandeau cinéma). La connexion seule ne démarre pas la séance.
4. Utiliser **Pause** et **Reprendre** si nécessaire. Le temps actif et la distance n’augmentent pas pendant la pause.
5. À la fin, cliquer sur **Stop**, puis choisir **Enregistrer** ou **Ignorer**. Stop ne vaut pas enregistrement définitif.
6. Retrouver la sortie dans **Historique** après enregistrement.

Une séance arrêtée restant à enregistrer peut aussi apparaître dans l’historique avec les actions **Enregistrer cette séance** et **Ignorer cette séance**.

### Comprendre les compteurs

| Indication | Signification |
| --- | --- |
| **Puissance 3 secondes** | Puissance mesurée par le trainer, lissée sur trois secondes pour l’affichage. Les mesures brutes restent enregistrées. |
| **Cadence** | Tours de pédalier par minute, selon les données reçues du trainer. |
| **Vitesse / distance** | En Cog/Ride, estimation de simulation. En cassette classique, vitesse issue du trainer. |
| **Rapport et pente demandés** | Réglages demandés par l’utilisateur. Les indications de confirmation du trainer permettent de distinguer demande et application effective. |
| **Cible** | Puissance à suivre pendant l’étape de l’entraînement. |
| **Moy. intervalle** | Moyenne des watts bruts depuis le début de l’étape, pondérée par le temps. Elle repart à zéro à chaque étape ; pauses et données absentes sont exclues, les 0 W mesurés sont inclus. |

## 7. Entraînements Intervals.icu et parcours

**Entraînement :** configurer Intervals dans **Profil**, ouvrir **Entraînements**, choisir la période, charger le calendrier et sélectionner une séance structurée utilisable. Pendant la sortie, le graphique, la cible, le temps restant, la moyenne de l’intervalle et les indications **+ / −** guident l’effort.

**Il ne s’agit pas de mode ERG :** le trainer ne se règle pas automatiquement sur la cible en watts. Ajuster soi-même la pente, les rapports et la cadence. La moyenne d’intervalle est une information complémentaire ; elle ne commande pas la résistance.

**Parcours :** ouvrir **Parcours → Importer un GPX…**, choisir un fichier avec altitudes, régler le nombre de tours, puis **Choisir ce parcours**. La pente suit ensuite la distance parcourue. Le bouton **Sortie libre** retire le parcours avant la séance.

## 8. Regarder une vidéo avec ses compteurs

### Compteurs détachés

Cliquer sur **Compteurs détachés ↗** pour afficher une fenêtre indépendante au premier plan. Choisir l’encart ou le bandeau, déplacer/redimensionner la fenêtre, puis régler le thème et le fond avec les commandes de personnalisation.

Cette option sert aussi avec un navigateur ou une plateforme non disponible dans l’espace Média. Fermer les compteurs ne termine pas la séance. Selon le lecteur et son mode plein écran, utiliser le mode fenêtré si la superposition ne reste pas visible.

### Média et cinéma

Ouvrir **Média**, choisir une plateforme et se connecter directement sur son site. **Mode cinéma** agrandit le lecteur et garde les compteurs en haut. **Apparence** permet de choisir le thème et la transparence du fond ; les préférences sont mémorisées.

La lecture dépend du service, de ses protections, de l’abonnement et de sa compatibilité avec WebView2. L’ouverture du site ne garantit pas la lecture. En cas de refus, utiliser le navigateur habituel avec les compteurs détachés.

## 9. Historique, Strava et Intervals.icu

Les connexions se configurent dans **Profil**, séparément pour chaque cycliste :

- **Strava :** ouvrir **Connecter Strava…**. La configuration actuelle demande une application API Strava personnelle et ses Client ID/Client Secret, puis une autorisation dans le navigateur. Les instructions sont affichées dans la fenêtre ; les secrets restent sur le compte Windows. Ne jamais les joindre à un ticket de support.
- **Intervals.icu :** ouvrir **Intervals.icu…**, saisir l’ID d’athlète et la clé API du compte, puis **Vérifier et enregistrer**.
- L’envoi automatique vers chaque plateforme est **optionnel** et se règle dans le profil. Il intervient après l’enregistrement de la séance.

Pour un envoi manuel, ouvrir **Historique**, sélectionner une séance enregistrée contenant des mesures, puis **Envoyer vers Strava**, **Envoyer vers Intervals** ou **Exporter TCX**. Une séance en cours ou seulement arrêtée ne peut pas être envoyée avant son enregistrement.

Pour les nouveaux envois, le **titre** est le nom de l’entraînement sélectionné, ou **Free ride**. La **description** est **Sortie virtuelle - DAx Ride**. Les activités déjà synchronisées ne sont pas renommées.

## 10. Mettre à jour et demander de l’aide

Dans **Mises à jour**, vérifier la version disponible puis télécharger l’installateur. Terminer la séance, fermer DAx RIDE, extraire l’archive et lancer `DAxRIDE-Setup.exe`. Les profils, séances et connexions sont conservés dans **`%LOCALAPPDATA%/RideControl`**. La mise à jour ne s’installe pas automatiquement pendant une séance.

| Problème | Premier contrôle |
| --- | --- |
| Aucun appareil détecté | Bluetooth Windows actif, trainer alimenté, manettes réveillées, autres applications déconnectées. Relancer Rechercher. |
| Manettes connectées mais boutons sans effet | Vérifier les deux côtés, le montage cassette/Cog et, pour Ride, la connexion Zwift de déverrouillage. Tester les commandes à l’écran. |
| Les flèches ne naviguent plus | Cliquer dans DAx RIDE pour lui redonner le focus. Les menus du lecteur vidéo ne sont pas concernés. |
| Les rapports ne changent pas | En cassette classique, c’est normal : utiliser le dérailleur. En Cog/Ride, vérifier la connexion et les confirmations. |
| La pente ne change pas manuellement | Vérifier qu’aucun parcours GPX n’est actif et que le trainer est connecté. |
| Aucune puissance ou cadence | Réveiller le trainer en pédalant et contrôler sa connexion. Une valeur absente ne vaut pas 0. |
| Impossible d’envoyer une séance | Séance enregistrée avec mesures, connexion de la plateforme configurée dans le profil concerné, Internet disponible. Lire le message affiché avant de réessayer. |

Pour signaler un problème, ouvrir une [Issue](https://github.com/DAxWatts/DAxRide/issues) avec la version de DAx RIDE, Windows, les modèles/firmwares du matériel, les étapes et le message exact. Masquer les identifiants personnels et ne pas publier de mots de passe, clés API ou jetons.

## Nouveautés de la version 1.2.4 : entraînements et test FTP

La page **Entraînements** propose deux catégories :

- **Entraînements génériques** : séances intégrées à DAx RIDE, dont le test FTP Ramp, utilisables sans Intervals.icu.
- **Entraînements personnels** : vos séances Intervals.icu. Les séances vélo du jour sont récupérées à chaque ouverture de cette page si le compte du profil est configuré. Vous pouvez choisir une autre période puis actualiser. En cas de problème réseau, les séances du jour déjà présentes en cache restent accessibles.

### Test FTP Ramp sans ERG

1. Choisir **Entraînements génériques → Choisir le test FTP Ramp**, puis démarrer la séance.
2. Effectuer 5 minutes d’échauffement libre.
3. Suivre les paliers de 60 secondes : 100 W, 120 W, 140 W, etc. Ajuster soi-même pente et rapports, avec une cadence régulière, sans sprint. La résistance ne suit pas automatiquement la cible : aucun mode ERG n’est activé.
4. Cliquer sur **Stop** dès que la cible ne peut plus être tenue, puis enregistrer ou ignorer la séance.
5. Lire la FTP estimée : **75 % de la meilleure minute glissante entièrement mesurée pendant les paliers**, calculée sur les watts bruts. Une pause invalide le test ; une interruption ne donne pas de résultat validé. L’estimation suppose que les cibles ont été suivies jusqu’à épuisement.
6. Reporter la valeur souhaitée dans le profil : elle n’est jamais remplacée automatiquement.

Le test ne se combine pas avec un parcours à pente automatique : choisir le test retire le parcours sélectionné, et choisir un parcours retire le test.

Le démarrage depuis **Média** conserve la vidéo et la sélection de séance/parcours. Le bandeau cinéma comporte aussi les boutons **Démarrer** et **Stop**.

## Nouveautés de la version 1.2.5 : médias et Strava

**HBO Max** et **CANAL+** sont accessibles depuis Média, avec le mode cinéma et son bandeau de compteurs. Connectez-vous directement sur le site officiel avec votre abonnement. La lecture des contenus protégés dépend de leur compatibilité avec le lecteur intégré. Les compteurs détachés restent disponibles pour accompagner un navigateur externe.

Strava renouvelle désormais l’autorisation après un refus HTTP 401 et effectue une seule nouvelle tentative. Un envoi interrompu ou ambigu n’est jamais renvoyé automatiquement. Les messages distinguent les autorisations expirées (401), les accès refusés (403) et les quotas temporaires (429). Si nécessaire, reconnectez votre compte depuis Profil.

Le changement d’adresse API annoncé par Strava pour le 4 janvier 2027 est préparé dans cette version. Avant cette date, DAx RIDE conserve l’adresse actuelle.
