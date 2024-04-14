# Implémentation Mail

Le Serveur Mail constitue un élément crucial de toute infrastructure de communication, permettant l'envoi, la réception et la gestion des e-mails. Pour déployer efficacement ce service, nous allons nous concentrer sur la configuration et la gestion du serveur mail en utilisant l'image docker-mail-server

## Fichiers de configuration :
* **Zones** : Nous avons ajouté un RR mx ainsi qu'un A pour lier le serveur mail à notre zone DNS. Nous avons aussi ajouté 3 RR TXT afin de configurer les services SPF, DKIM et DMARC.
* **mailserver.env** : C'est un fichier d'environnement qui contient tout l'environement du serveur mail.

## Fonctionnement d'un serveur mail:
* **Réception des e-mails** : Le serveur mail reçoit les e-mails entrants provenant d'autres serveurs de messagerie. Cela se fait via le protocole SMTP (Simple Mail Transfer Protocol).

* **Stockage des e-mails** : Les e-mails entrants sont stockés dans des boîtes aux lettres électroniques jusqu'à ce que les destinataires les consultent.

*    **Envoi d'e-mails** : Lorsqu'un utilisateur envoie un e-mail, le serveur mail l'accepte via SMTP et le transfère au serveur de messagerie du destinataire.

*    **Gestion des utilisateurs** : Le serveur de messagerie gère les comptes d'utilisateurs, y compris la création de nouveaux comptes, la suppression et la modification des paramètres de compte.

*    **Authentification** : Les utilisateurs peuvent s'authentifier auprès du serveur mail pour envoyer des e-mails et accéder à leur boîte de réception. Cela peut se faire via des protocoles tels que POP3 (Post Office Protocol) ou IMAP (Internet Message Access Protocol).

## Caractéristiques clés :

*    **Protocoles de communication** : SMTP pour l'envoi, POP3 ou IMAP pour la récupération.

*    **Stockage des e-mails** : Les e-mails sont stockés dans des boîtes aux lettres électroniques, souvent au format mbox ou maildir.

*    **Listes de diffusion** : Les serveurs de messagerie peuvent prendre en charge des listes de diffusion pour envoyer des e-mails à un groupe de destinataires.

*    **Filltrage des spams** : Les serveurs de messagerie sont souvent équipés de filtres anti-spam pour réduire les courriers indésirables tel que SpamAssassin.

*    **Sécurité** : Les serveurs de messagerie mettent en œuvre des mesures de sécurité telles que le chiffrement des communications (SSL/TLS), l'authentification des utilisateurs et le filtrage des virus.

## Configuration de sécurité:

*    TLS (Transport Layer Security) : TLS est un protocole de cryptage qui sécurise les communications entre les serveurs de messagerie en les chiffrant. L'utilisation de TLS empêche les tiers de lire ou de modifier les données pendant la transmission des e-mails. Il est essentiel de configurer le serveur mail pour utiliser TLS lors de la communication avec d'autres serveurs de messagerie pour garantir la confidentialité des e-mails. Cependant, il est préférable d'y ajouter un chiffrement de bout en bout tel que s/MIME ou PGP.

*    DKIM (DomainKeys Identified Mail) : DKIM est un protocole qui permet de vérifier l'authenticité des e-mails en associant une signature numérique au domaine de l'expéditeur. Lorsqu'un serveur de messagerie reçoit un e-mail avec une signature DKIM, il peut vérifier cette signature auprès du serveur DNS du domaine expéditeur pour s'assurer que l'e-mail n'a pas été falsifié en transit. La mise en place de DKIM aide à lutter contre la fraude par e-mail et à garantir la légitimité des messages.

*    DMARC (Domain-based Message Authentication, Reporting, and Conformance) : DMARC est une politique de sécurité qui complète DKIM et SPF en spécifiant comment les e-mails non authentifiés doivent être traités. Avec DMARC, les propriétaires de domaines peuvent indiquer aux serveurs de messagerie comment gérer les e-mails qui échouent aux vérifications DKIM et SPF, par exemple en les rejettant ou en les plaçant dans le dossier de courrier indésirable. DMARC fournit également des rapports sur l'activité des e-mails envoyés depuis un domaine, ce qui permet aux propriétaires de surveiller et de protéger leur réputation d'expéditeur.

*    SPF (Sender Policy Framework) : SPF est un mécanisme de vérification d'authenticité des e-mails qui permet à un serveur de messagerie de vérifier si l'adresse IP d'un expéditeur est autorisée à envoyer des e-mails au nom d'un domaine donné. Le propriétaire du domaine spécifie les adresses IP autorisées à envoyer des e-mails pour son domaine dans un enregistrement SPF DNS. Lorsqu'un serveur de messagerie reçoit un e-mail, il vérifie l'enregistrement SPF du domaine de l'expéditeur pour déterminer si l'expéditeur est légitime.