# Analyse de sécurité

La sécurité informatique est un point important au sein d'une infrastructure IT car elle protège les données utilisateurs et données critiques, ainsi que les systèmes de l'entreprise contre les menaces externes et internes. Mettre en place de la sécurité dans un système assure l'intégrité, la disponibilité et la confidentialité des informations, ce qui est crucial dans un environnement où les attaques cybernétiques sont de plus en plus sophistiquées et fréquentes. Sans mesures de sécurité robustes, les systèmes sont vulnérables aux intrusions qui peuvent entraîner des problèmes avec de grosses répercussions, tels que des pertes financières importantes, des dommages à la réputation, et même des interruptions d'activité catastrophiques. De plus, la réglementation en matière de protection des données personnelles et professionnelles s'intensifie, rendant la conformité à ces normes non seulement prudente mais également obligatoire. Ainsi, intégrer la sécurité informatique dès la conception des systèmes réseau et administratifs n'est pas seulement une mesure préventive, mais aussi une stratégie alignée sur les besoins légaux et commerciaux contemporains.

Dans le cadre de ce projet, nous avons un client fictif sous le nom de Woodytoys qui aimerait digitaliser son entreprise et avoir le contrôle et la gestion de l’infrastructure informatique.

## 1. Identification des biens
Woodytoys dispose premièrement d'un serveur privé virtuel pour héberger l’ensemble de l’infrastructure. Ce serveur est essentiel car il assure le bon fonctionnement des services critiques. Ensuite, sur ces VPS, il se trouve plusieurs biens immatériels et logiques, nous allons les classer selon la valeur et l’importance de ces biens.

* **Base de données MariaDB** :  Ce bien est de la plus haute importance et le plus critique car il contient toutes les informations privées de l'entreprise, telles que les données clients, les transactions financières et les informations de produits. Une perte, un vol ou une altération de ces données pourrait avoir des conséquences désastreuses tant sur le plan opérationnel que financier.
* **Docker Swarm** : Ce système de haute disponibilité est crucial pour le bon fonctionnement de l'infrastructure IT. Il permet de maintenir les services en fonctionnement même en cas de défaillance d'un composant, ce qui en fait un bien précieux pour la continuité des opérations.
* **Serveurs Web Nginx** :  Étant le point de contact avec les clients via le web, ils sont essentiels pour la présence en ligne de l'entreprise et pour les interactions clients. Leur compromission pourrait non seulement affecter la disponibilité des services mais aussi l'image de l'entreprise.
* **Service PHP** : Ce service, qui gère le contenu dynamique des pages web, joue un rôle vital dans l'interaction avec les utilisateurs finaux et la personnalisation de l'expérience client. Bien que critique, son impact en cas de compromission est légèrement inférieur à celui des serveurs Web directement exposés.
* **Serveur mail Postfix** : Important pour la communication interne et externe, sa compromission pourrait conduire à des pertes d'informations sensibles et à des attaques de phishing ciblées.
* **Système DNS Bind9** : Bien qu'essentiel pour le routage des requêtes réseau, une compromission du DNS peut être mitigée plus rapidement et avec moins de conséquences directes sur les données critiques de l'entreprise par rapport aux autres biens listés.

Nous pouvons représenter tous ces services avec ce schéma réseau qui montre comment l'infrastructure est faite :  
![Shema réseau admin II](https://github.com/gaggaetan/admin-II/assets/104975033/93504a12-6d9d-4eb6-9cbc-38371c954ead)
Dans ce schéma réseau, nous pouvons voir que pour se connecter au VPS en SSH, nous devons utiliser le port 50501. Par défaut, tous les ports sont fermés sur le VPS niveau sécurité sauf ceux indiqués sur le schéma, comme par exemple : le 80 et 443 utilisés par le conteneur WEB. Nous allons aussi avoir 2 sous-réseaux, un premier qui connecte le conteneur WEB au PHP et aussi un deuxième qui connecte le PHP à la DB.



De plus, il existe d'autres biens immatériels et plutôt moraux, tels que la réputation de l’entreprise, les données personnelles des clients et également nuire aux collaborateurs. Si une entreprise subit une attaque telle qu’un vol de données, la réputation de l’entreprise va se dégrader aux yeux du grand public, des clients pourraient voir leurs données personnelles apparaître en ligne comme leurs adresses de livraison ou leurs e-mails et se retrouver dans des bases de données de spam, etc. Les collaborateurs seront également affectés car cela pourrait avoir un effet boule de neige.

## 2. Vulnerabilités et menaces

Comme nous avons pu le voir, nous avons de nombreux biens dans notre infrastructure. Ces biens peuvent tous nous apporter des vulnérabilités différentes et donc nous amener à des menaces potentiellement utilisables par des personnes avec des intentions malveillantes. C’est pourquoi il est intéressant de faire une liste de toutes ces vulnérabilités que nos biens peuvent avoir d’un niveau logiciel et infrastructure pour avoir une vision claire de tout ce qui se passe réellement en production. 
Nous allons commencer par les menaces infrastructures :

* **Connection au VPS** : Pour la connexion au VPS, nous utilisons un mot de passe fort avec un nombre de 3 tests maximum à la suite. Le port de connexion SSH a été changé en « 50501 ». La connexion se fait pour toutes les personnes voulant se connecter dessus en tant qu’utilisateur « gaetan » qui n’a pas accès aux commandes root. Mais celui-ci est toujours accessible avec le même mot de passe (ce qui pourrait amener à des soucis de sécurité).
* **Danger Infrastructure** : Pour l’infrastructure, nous utilisons un VPS loué chez OVH, cela nous permet de toujours avoir notre service « up and running ». La vulnérabilité de cette mise en place est le non-contrôle absolu sur toute l’infrastructure en cas de soucis (coupure courant, incendie,…). Ce mécanisme veut aussi dire que nos informations les plus confidentielles qui se trouvent dans notre base de données sont administrées par OVH.

Et voici les menaces/vulnérabilités au niveau logiciel :
* **DNS Bind9** : Pour le DNS, nous avons une vulnérabilité bien connue qui est le cache poisoning qui consiste à changer les réponses du DNS dans son cache temporairement et rediriger ses utilisateurs vers la destination qu’on veut. Niveau vulnérabilités, nous avons aussi le DDoS de notre DNS qui est unique et pourrait être facilement down. On pourrait aussi l’utiliser pour générer un grand nombre de requêtes avec la recrute.
* **Web NGINX** : Pour notre site web qui est la vitrine du site, nous avons comme vulnérabilité la confidentialité de notre site web qui doit être en https pour utiliser TLS et crypter toutes les informations lors du passage de celles-ci sur le web.
* **Serveur Mail** : Sur un serveur mail, nous avons de nombreuses vulnérabilités bien connues actuellement comme le Spam et le phishing, qui sont tous les deux des mails indésirables que nous devons arrêter et reconnaître le plus tôt possible pour éviter qu’ils soient en contact avec l’utilisateur (et qui en cas de phishing pourrait faire de gros dégâts). Nous allons aussi faire en sorte de configurer TLS sur nos mails pour les rendre confidentiels sur le web. Une dernière vulnérabilité bien connue de nos jours est le principe de changer le nom de l’expéditeur et qu’on puisse se faire passer pour quelqu’un d’autre.
* **MairiaDB** : Dans notre projet, notre base de données ne contient pas d’informations sensibles mais nous allons tout de même tenter de la sécuriser au maximum pour éviter tout souci futur. Premièrement, nous avons les injections SQL qui sont très fréquemment testées par de nombreuses personnes malveillantes. Nous devons aussi faire en sorte que chaque personne qui y a accès ait les droits minimums qu’elle a besoin pour éviter les vols de données. Un dernier danger que nous avons avec notre DB est sa persistance en cas d’attaque.


## 3. Analyse des risques
| # | Menace                    | Probabilité| Impact    | Estimation du risque| Contre-mesure |
|---|---------------------------|------------|-----------|---------------------|---------------|
| 1 | ID spoofing               | Faible     | Fort      | Moyen               | Configurer le DNSSEC|
| 2 | Cache Poisoning           | Faible     | Fort      | Moyen               | Configurer le DNSSEC|
| 3 | DDOS                      | Moyenne    | Fort      | Fort                | Redondance, back-up et service anti-DDOS|
| 4 | Attaques brute force SSH  | Moyenne    | Fort      | Fort                | Mot de passe fort et utilisation de Fail2Ban|
| 5 | Injections SQL            | Moyenne    | Faible    | Moyen               | Utilisation de pare-feu applicatif et utilisation des requêtes paramétrées|
| 6 | Cross-Site Scripting      | Faible     | Moyen     | Moyen               | Échapper les données avant de les afficher|
| 7 | Spam                      | Élevée     | Faible    | Faible              | Activer SpamAssassin et configurer DMARC|
| 8 | Phishing                  | Élevée     | Moyen     | Faible              | Activer SpamAssassin et configurer DMARC|
| 9 | Menace physique du serveur| Faible     | Fort      | Moyen               | Nous n'avons aucune emprise sur les serveurs d'OVH|

## 4. Contre-mesures

* **Le DNSSEC** : Le DNSSEC (Domain Name System Security Extensions, extensions de sécurité du système de noms de domaine) est une signature cryptographique qui est ajoutée aux enregistrements DNS afin de sécuriser les données transmises sur les réseaux IP en garantissant l'authenticité et l'intégrité des données DNS.

* **La redondance, back-up et service anti-DDOS** : En ayant des systèmes redondants et des sauvegardes régulières, une organisation peut rapidement restaurer ses services après une attaque DDoS. Les services anti-DDoS (WAF), dont ce qu'on appelle des pare-feux applicatifs web. Il s'agit d'un dispositif qui sert à bloquer une attaque DDos. Son principe de fonctionnement est simple en théorie. Néanmoins, dans la pratique, il nécessite la mobilisation d'un certain nombre de ressources.

* **Mot de passe fort et utilisation de Fail2Ban** : Utiliser des mots de passe forts et des politiques de gestion des mots de passe robustes est une première ligne de défense contre les attaques par force brute et les compromissions de compte. Fail2Ban est un logiciel qui surveille les tentatives de connexion échouées et bloque automatiquement les adresses IP suspectes après un certain nombre de tentatives de connexion, réduisant ainsi le risque d'attaques par brute force.

* **Utilisation de pare-feu applicatif et utilisation des requêtes paramétrées** : Les pare-feu applicatifs inspectent et filtrent le trafic HTTP/HTTPS au niveau de l'application pour détecter et bloquer les attaques web, telles que les injections SQL, les attaques XSS et les attaques de contournement d'authentification. Lorsqu’un développeur utilise des requêtes paramétrées, il doit définir l’intégralité du code SQL, puis passer chaque paramètre. Il est donc impossible pour un attaquant de modifier l’objet de la requête ultérieurement.

* **Échapper les données avant de les afficher** :  Il vous faut considérer que tous les éléments Internet ne sont pas sécurisés. Il faut les vérifier avant que le serveur Web ne puisse les recevoir. La méthode la plus sûre est de l’insérer sur une liste blanche. Le fait de scanner les ressources arrivant sur votre site Internet et d’autoriser l’accès seulement aux contenus fiables constitue un excellent moyen de protection contre le type de faille de sécurité cross-site scripting. Il vous faut considérer que tous les éléments Internet ne sont pas sécurisés. Il faut les vérifier avant que le serveur Web ne puisse les recevoir. La méthode la plus sûre est de l’insérer sur une liste blanche (comme dans le module de navigateur NoScript). Le fait de scanner les ressources arrivant sur votre site Internet et d’autoriser l’accès seulement aux contenus fiables constitue un excellent moyen de protection contre le type de faille de sécurité cross-site scripting.

* **Activer SpamAssassin et configurer DMARC** : SpamAssassin est un logiciel anti-spam qui analyse les e-mails entrants et les filtre en fonction de divers critères pour identifier et bloquer les e-mails non sollicités, il vérifie également si l'adresse du site Web du destinataire et du serveur à partir duquel l'e-mail a été envoyé n'est pas inclus dans des bases anti-spam spéciales (listes noires), et valide également l'e-mail en termes de normes généralement acceptées. Le DMARC (Message Authentication Reporting et Conformance) basé sur le domaine est un protocole de sécurité des e-mails. Le DMARC vérifie les expéditeurs d'e-mails en s'appuyant sur les protocoles DNS, DKIM et SPF et annonce ce qu’il faut faire en cas d’échec d’un test de validation d’un e-mail.




## 5. Gestion des risques résiduels et procédures de détection/réaction/récupération

La gestion des risques résiduels implique l'acceptation, la mitigation ou le transfert des risques qui subsistent après que toutes les mesures de contrôle préventives ont été mises en place. Voici quelques approches spécifiques :

1. **Acceptation des Risques:**
* Critère d'Acceptation : Déterminer un seuil de risque acceptable pour l'entreprise. Si le risque résiduel est inférieur à ce seuil, il peut être accepté.
* Surveillance Continue : Même les risques acceptés nécessitent une surveillance pour s'assurer qu'ils restent dans les limites acceptables.

2. **Mitigation Supplémentaire:**
* Renforcement des Contrôles : Améliorer les mesures de sécurité existantes, comme renforcer les politiques de mots de passe ou augmenter la redondance des systèmes critiques.
* Formation et Sensibilisation : Continuer à former le personnel sur les meilleures pratiques de sécurité et les menaces émergentes.

3. **Transfert des Risques:**
* Assurances : Souscrire une assurance contre les cyberattaques peut aider à gérer les impacts financiers des incidents de sécurité.
* Outsourcing : Externaliser certaines fonctions à des tiers spécialisés pour réduire l'exposition aux risques.

###  Procédures de Détection, Réaction et Récupération

1. **Détection:**
* Surveillance des Systèmes : Utiliser des outils de surveillance réseau et des solutions SIEM (Security Information and Event Management) pour détecter les activités suspectes en temps réel.
* Tests de Pénétration et Audits Réguliers : Réaliser périodiquement des tests de sécurité pour identifier et corriger les vulnérabilités.

2. **Réaction:**
* Plan de Réponse aux Incidents : Développer et maintenir un plan détaillé qui définit les rôles et les responsabilités, les procédures de communication et les étapes à suivre en cas d'incident.
* Équipes d'Intervention : Constituer des équipes spécialisées prêtes à intervenir rapidement pour contenir et éliminer les menaces.

3. **Récupération:**
* Plans de Continuité des Activités et de Reprise après Sinistre : Préparer des plans pour assurer une reprise rapide et efficace des opérations après un incident, minimisant ainsi l'interruption des activités.
* Sauvegardes Régulières : Mettre en place une politique de sauvegardes fréquentes et testées pour pouvoir restaurer rapidement les données en cas de perte.

4. **Revues Post-Incident:**
* Analyse des Causes Profondes : Après un incident, conduire une analyse pour identifier les causes profondes et ajuster les politiques de sécurité pour prévenir les incidents futurs.
* Mise à jour des Plans de Réponse : Réviser et améliorer continuellement les plans de réponse aux incidents et de reprise après sinistre basés sur les leçons apprises.


## 6. Amélioration continue

L’amélioration continue est un élément central dans la gestion de la sécurité informatique d'une infrastructure IT. Ce processus systématique vise à optimiser les pratiques, les procédures et les technologies au fil du temps pour renforcer la sécurité, accroître l'efficacité et réduire les risques. Voici comment l’amélioration continue peut être implémentée et entretenue au sein de l'entreprise :

1. **Évaluation Baseline**

L’amélioration commence par une évaluation complète de l’état actuel des systèmes, des politiques et des procédures. Cela inclut une cartographie précise des biens, une analyse des risques associés, et une revue des incidents de sécurité antérieurs. Cette évaluation sert de baseline pour mesurer les progrès et identifier les domaines nécessitant des améliorations.

2. **Définition des Objectifs**

Sur la base de l’évaluation initiale, définir des objectifs clairs et mesurables pour l'amélioration. Ces objectifs doivent être alignés avec les objectifs stratégiques de l'entreprise, tels que la réduction des temps d'arrêt, l'amélioration de la réponse aux incidents, et l'optimisation des coûts de sécurité.

3. **Mise en Œuvre des Changements**

Introduire des changements basés sur les priorités identifiées. Cela peut inclure la mise à jour de technologies obsolètes, la modification des processus de surveillance et de réponse, ou encore la formation continue du personnel sur les nouvelles menaces et les meilleures pratiques de sécurité. Chaque changement doit être soigneusement planifié et documenté pour garantir une transition fluide et efficace.

4. **Surveillance et Revue**

Une fois les changements mis en place, une surveillance continue est cruciale pour évaluer l'efficacité de ces nouvelles mesures. Utiliser des indicateurs de performance clés (KPIs) adaptés pour mesurer les améliorations, identifier les défaillances et ajuster les plans d'action. Les audits réguliers et les tests de pénétration périodiques aident également à détecter les vulnérabilités non identifiées lors des phases précédentes.

5. **Feedback et Adaptation**

Le feedback, qu'il soit interne ou issu de revues externes, est vital pour l’amélioration continue. Encourager une culture de transparence et de feedback constructif permet de découvrir rapidement les lacunes et d'adapter les stratégies en conséquence. La capacité d'adaptation est particulièrement importante dans un domaine comme la cybersécurité, où les menaces évoluent constamment.

6. **Documentation et Formation**

Documenter chaque étape du processus d'amélioration est essentiel pour maintenir la cohérence et faciliter l'orientation des nouvelles recrues. La documentation détaillée aide également lors des audits de conformité et des revues de sécurité. Parallèlement, une formation régulière et mise à jour du personnel assure que l'équipe reste compétente face aux nouveaux défis de sécurité.

7. **Revue Itérative**

L'amélioration continue est un cycle sans fin. Chaque cycle de revue doit être suivi par une nouvelle phase de planification, d'exécution et de revue. Ainsi, l'entreprise peut rester proactive face aux menaces et alignée avec les meilleures pratiques du secteur.

En intégrant ces principes d’amélioration continue dans sa stratégie de sécurité, l'entreprise peut non seulement augmenter la sécurité de son infrastructure mais aussi optimiser ses opérations et maintenir une posture de sécurité dynamique et réactive face aux menaces informatiques en évolution.

***

### Bibliograpie
* [Risque IT Gestion des risques](https://partenordigital.com/2023/07/risque-it-risques-informatiques-cybersecurite/)
* [Risques informatiques](http://www.clusib.be/wp/wp-content/uploads/2012/11/Risquesinformatiques_fr.pdf.pdf)
* [Cyber security managment](https://www.cybersecuritycoalition.be/content/uploads/cybersecurity-incident-management-guide-FR.pdf)
* [Plan reponse incidents](https://www.varonis.com/fr/blog/plan-reponse-incidents)
* [Continuous Improvment](https://www.atlassian.com/fr/agile/project-management/continuous-improvement)
* [Process Improvement Methodologies](https://asana.com/fr/resources/process-improvement-methodologies)
* [Amélioration continue : le cycle de qualité IT](https://www.antares.fr/amelioration-continue/
* ChatGPT à été utilisé afin de corriger les fautes d'orthographe en gardant la structure originelle.
#:~:text=Le%20principe%20de%20l%27amélioration,niveaux%20de%20performance%20plus%20élevés.)

