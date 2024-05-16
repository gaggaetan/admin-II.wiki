# Comment opérer un monitoring avec CheckMK

## C'est quoi CheckMk ?

Checkmk est un logiciel de surveillance réseau développé par Mathias Kettner, disponible en version open source depuis 2007. Il existe plusieurs versions de Checkmk, notamment la Checkmk Raw Edition (CRE), qui est open source et contient 90 % du code de la version complète. La Checkmk Enterprise Edition (CEE) est gratuite jusqu'à 10 appareils par instance, tandis que la Checkmk Managed Services Edition (CME) offre une collaboration directe avec les clients et des options de personnalisation pour les entreprises.

L'un des atouts de Checkmk réside dans ses agents performants, écrits en C++ et BASH, capables d'augmenter significativement les mesures collectées, notamment en environnement Windows grâce à l'API du système d'exploitation. Checkmk inclut également l'Open Monitoring Distribution (OMD), un outil de gestion des instances virtuelles qui garantit une installation réussie sur n'importe quelle distribution GNU/Linux. OMD permet de créer des utilisateurs et de déléguer des tâches, facilitant ainsi la gestion et le déploiement des instances Checkmk.

Pour les communications, Checkmk Open Source utilise xinetd, un dérivé avancé d’inetd, via le port 6556. Ce protocole, bien que vieillissant, reste efficace pour gérer un grand nombre de connexions avec des ressources matérielles limitées. En résumé, Checkmk se distingue par son historique solide, ses agents puissants, et ses outils de gestion intégrés, offrant une solution complète pour la surveillance réseau.

## Comment fonctionne Checkmk ?

près avoir exploré les différentes versions de Checkmk et leurs spécificités, il est important de comprendre comment fonctionne ce logiciel de surveillance réseau en se concentrant sur son architecture et les services qui le composent.

**Architecture générale de Checkmk**

Checkmk est conçu pour surveiller une vaste gamme de dispositifs et services réseau. Il fonctionne en collectant des données à partir de différents agents installés sur les systèmes à surveiller et en les traitant sur un serveur central.
 
**Agents de surveillance**

Les agents de Checkmk, écrits en C++ et BASH, sont installés sur les systèmes à surveiller. Ces agents collectent des données sur les services et les logiciels installés, puis envoient ces informations au serveur Checkmk. Les agents peuvent surveiller des environnements Windows en appelant directement l’API du système d’exploitation, ce qui simplifie la configuration et maximise la compatibilité.

**xinetd**

Checkmk utilise xinetd (Extended Internet Services Daemon) pour gérer les connexions réseau et les requêtes des agents. xinetd écoute sur le port 6556 et démarre le processus de l'agent Checkmk lorsqu'une connexion est établie. Cela permet une utilisation efficace des ressources système en démarrant les agents uniquement lorsque cela est nécessaire.

**Serveur central**

Le serveur central de Checkmk est généralement hébergé sur une distribution GNU/Linux. Il inclut plusieurs composants essentiels :

1. **Apache** : Apache HTTP Server est utilisé pour fournir l’interface web de Checkmk. Cette interface permet aux utilisateurs de configurer, gérer et visualiser les données de surveillance.
2. **Nagios** : Historiquement, Checkmk a été développé comme un plugin pour Nagios. Le noyau Nagios peut encore être utilisé pour gérer certaines fonctionnalités de base, bien que Checkmk ait développé son propre noyau pour les éditions Enterprise.
3. **PNP4Nagios** : Cet outil est utilisé pour la création de graphiques basés sur les données collectées par Checkmk, offrant une visualisation claire des métriques de performance.
4. **Thruk et ICINGA** : Checkmk peut intégrer Thruk comme interface de surveillance et ICINGA pour une surveillance améliorée et plus flexible des infrastructures.

**Open Monitoring Distribution (OMD)**

OMD facilite l’installation et la gestion des instances de Checkmk en incluant tous les composants nécessaires dans un package unique. Cela garantit une installation simplifiée et cohérente sur différents systèmes.

**Communication**

Les agents envoient les données collectées au serveur central via xinetd. Les informations sont ensuite traitées par Checkmk et stockées dans des bases de données pour être analysées et visualisées. Les alertes et notifications peuvent être configurées pour informer les administrateurs en cas de problèmes détectés.

**Interface Web**

L’interface web de Checkmk, servie par Apache, permet aux utilisateurs de configurer la surveillance, de visualiser les données collectées, et de gérer les alertes et les notifications. Cette interface est essentielle pour une gestion intuitive et centralisée de la surveillance réseau.

## Comment installer Checkmk ?
Checkmk peut être installé de deux manières principales sur une instance Linux (il est recommandé d’installer un service de surveillance sur un serveur Linux plutôt que sur une instance Windows) :

1. Avec un fichier .deb
2. Via une image du Docker Hub

Ces deux solutions présentent leurs avantages respectifs. Il est préférable d'opter pour une installation via Docker si des services sont déjà installés sur la machine. Installer via un fichier .deb signifie que les différents services mentionnés précédemment seront également installés, notamment Apache. Cela peut poser problème si un autre service, tel que Nginx, est déjà en cours d'exécution sur la machine.

Dans ce cas, la deuxième option est plus intéressante, car elle permet de choisir le port sur lequel Apache écoutera, évitant ainsi les conflits entre les deux services. Il suffira alors d'ajouter un fichier de configuration Nginx pour relier les deux.

Les différentes méthodes et la documentation pour l'installation sont disponibles sur le site de Checkmk : [Download Page Checkmk](https://checkmk.com/download?utm_content=headerCta).

## Comment commencer sur Checkmk ?
Une fois le service installé, un utilisateur et un mot de passe aléatoire sont générés pour se connecter en tant qu'administrateur. Il faut se connecter à l'URL paramétrée et utiliser ces identifiants. À partir de là, l'interface web est opérationnelle, et vous pouvez commencer à configurer vos agents.

Pour ajouter un agent sur le serveur où se trouve Checkmk, allez dans l'onglet "Setup", puis dans "Agents". Cherchez un agent pour une instance Linux, téléchargez le fichier .deb et envoyez-le sur le serveur. Installez ensuite ce package, qui n'est pas le service Checkmk en lui-même, mais un agent qui communiquera les ressources du serveur au service. Il sera probablement nécessaire d'enregistrer l'agent pour que le service le reconnaisse.

Ensuite, allez dans "Setup" et ajoutez un "Host". Donnez-lui un nom et renseignez son IP. Cliquez sur "Save & run service discovery". Checkmk enverra des requêtes à cette IP pour se connecter à l'agent. Si l'agent n'est pas reconnu, vérifiez que le pare-feu ne bloque pas le port 6556. Une fois ce port ouvert, vous pourrez voir les services que vous souhaitez surveiller sur le serveur.

Attention, les modifications effectuées ne sont pas encore enregistrées. Il faut aller dans l'option "Changes" en haut à gauche et accepter les changements. Une fois cela fait, votre premier host est configuré et vous pouvez commencer à ajouter des configurations, comme l'ajout de plugins pour surveiller les instances Docker de votre serveur.

Bien que Checkmk offre de nombreuses possibilités de configuration, il peut être gourmand en ressources. L'installation initiale nécessite au moins 1 Go de RAM. Avec trois utilisateurs connectés et deux instances Docker Odoo en parallèle sur la même machine, des ralentissements significatifs peuvent se produire. Sur un VPS avec 4 cœurs, 4 Go de RAM et 80 Go de mémoire, la charge peut devenir très élevée, saturant le système. Il est donc important de tenir compte de ce point lors de l'installation et de la configuration de Checkmk.

## Conclusion:

En résumé, Checkmk est un logiciel de surveillance réseau puissant et flexible, disponible en plusieurs versions adaptées à différents besoins. Son installation sur Linux peut se faire via un fichier .deb ou une image Docker, chaque méthode ayant ses avantages selon la configuration de votre serveur. L'interface web de Checkmk permet une gestion centralisée et intuitive des agents et des hôtes. Grâce à ses agents performants et à l'utilisation de xinetd pour les communications, Checkmk offre une solution robuste pour surveiller et gérer les infrastructures IT. Cependant, il est important de prendre en compte les ressources nécessaires pour son fonctionnement optimal, surtout sur des systèmes partagés. Les nombreuses fonctionnalités et options de configuration de Checkmk en font un outil de choix pour la surveillance réseau, mais une planification attentive des ressources est essentielle pour éviter les surcharges et garantir une performance fluide.