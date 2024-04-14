# Configuration Mail

## Fichier de zone: 
![image](https://github.com/gaggaetan/admin-II/assets/146443967/7638af00-b8f2-4072-a65d-5ad07ff5fa25)

Dans ce fichier, nous pouvons retrouver les 2 RR indespensables lors de la création d'un serveur mail:
1. @ IN MX 10 mail.l2-2.ephec-ti.be. : Définit l'enregistrement MX (Mail Exchange) pour le domaine. Il spécifie le serveur de messagerie qui gère les e-mails pour le domaine.
2. mail IN A 54.37.12.177 : Associe l'adresse IP 54.37.12.177 au sous-domaine "mail.l2-2.ephec-ti.be.". Cela indique que ce serveur héberge le service de messagerie pour ce domaine.

Nous pouvons aussi remarquer 3 RR TXT qui ont servi à la configuration de SPF, DKIM et DMARC.
1. l2-2.ephec-ti.be. IN TXT "v=spf1 mx -all" : Spécifie la politique SPF (Sender Policy Framework) pour le domaine, indiquant que les serveurs MX sont autorisés à envoyer des e-mails au nom de ce domaine, tandis que tous les autres serveurs sont interdits (all).
2. mail._domainkey.l2-2.ephec-ti.be. IN TXT "v=DKIM1; h=sha256; k=rsa; p=MIIBIjANBgkqhki..." ) : Spécifie la clé DKIM (DomainKeys Identified Mail) pour le sous-domaine "mail.l2-2.ephec-ti.be.", utilisée pour vérifier l'authenticité des e-mails envoyés depuis ce domaine.
3. _dmarc.l2-2.ephec-ti.be. IN TXT "v=DMARC1; p=quarantine; rua=mailto:postmaster@l2-2.ephec-ti.be; ruf=mailto:postmaster@l2-2.ephec-ti.be; sp=none; ri=86400" : Spécifie la politique DMARC (Domain-based Message Authentication, Reporting, and Conformance) pour le domaine, indiquant comment les e-mails qui échouent aux vérifications SPF et DKIM doivent être traités, ainsi que les adresses e-mail où envoyer les rapports.

![image](https://github.com/gaggaetan/admin-II/assets/146443967/88bd1ed1-d8ef-4aa7-b890-c3539f0113cc)

Il y a aussi le dossier docker-data/dms qui contient la configuration pour les clés de DKIM, les logs et d'autres configurations


