# Configuration DNS

La configuration de notre DNS via BIND9 se trouve dans 2 fichier, un fichier pour configurer le DNS (named.conf) et un deuxième pour configurer notre zone ou se trouve nos enregistrements (l2-2.zone).

## named.conf
Voici le fichier de configuration:

![named.conf](https://i.ibb.co/ZdTbLws/Screenshot-15.png)
### Section tls server-tls
Cette section configure les paramètres TLS (Transport Layer Security) pour DNS over TLS (DoT).

1. **cert-file:** Chemin vers le certificat de chaîne complet utilisé par le serveur.
2. **key-file:** Chemin vers la clé privée du certificat spécifié.
3. **protocols:** Définit les protocoles TLS autorisés (TLSv1.2 et TLSv1.3), les versions les plus sécurisées et couramment utilisées.
4. **ciphers:** Spécifie une liste de chiffrements autorisés pour renforcer la sécurité. Les options sélectionnées excluent les algorithmes considérés comme faibles ou vulnérables.
5. **prefer-server-ciphers:** Indique que le serveur doit préférer l'ordre de ses chiffrements plutôt que celui proposé par le client.
6. **session-tickets:** Désactivé pour améliorer la confidentialité de la session en empêchant leur réutilisation.

### Section options
Configure les paramètres généraux du serveur DNS.

1. **directory:** Chemin du répertoire où BIND stocke ses informations de mise en cache.
2. **version:** Masque la version du serveur BIND pour éviter que les attaquants n'exploitent des vulnérabilités connues liées à des versions spécifiques.
3. **allow-query:** Autorise les requêtes DNS de n'importe quel hôte.
4. **allow-query-cache:** Désactive la mise en cache des requêtes pour tous les utilisateurs.
5.** recursion:** Désactivée pour empêcher le serveur de faire des requêtes récursives, réduisant ainsi le risque d'attaques par amplification.
6. **listen-on / listen-on-v6:** Configure BIND pour écouter sur toutes les interfaces IPv4 et IPv6 respectivement.
7. **Commentaires DNS over TLS (DoT):** Ces lignes commentées concernant DNS over TLS indiquent que le serveur pouvait écouter sur le port 853, qui est standard pour DoT. Nous n'utilisons pas ces lignes pour l'instant

### Section zone
Configure une zone DNS spécifique.

1. **type master:** Indique que notre serveur est l'autorité principale pour la zone l2.2.
2. **file:** Emplacement du fichier de zone qui contient les enregistrements DNS.
3. **allow-transfer**: Restreint la transférabilité des enregistrements, ici désactivée (aucun transfert autorisé).
4. **dnssec-policy:** Applique une politique DNSSEC, ici default, qui peut être définie ailleurs dans la configuration pour spécifier comment les signatures DNSSEC doivent être gérées.
5. **inline-signing:** Active la signature DNSSEC directement dans le serveur pour cette zone.

## l2-2.zone
### Enregistrement SOA (Start of Authority)
![config zone](https://i.ibb.co/VYXgHG4/image-2024-04-14-235159623.png")

**Zone de base et Durée de vie par défaut (TTL)**
1. `$ORIGIN l2-2.ephec-ti.be.:` Cela définit le domaine de base pour tous les enregistrements qui suivent.
2. `$TTL 86400:` Le temps par défaut qu'un enregistrement doit être gardé en cache, ici 86400 secondes (1 jour).

**SOA - Autorité de la Zone**
1. Serveur principal : `ns.l2-2.ephec-ti.be.`
2. Email de l'administrateur : `l2-2.ephec-ti.be.` (remplace le premier . par @)
3. Refresh: 21600 secondes (6 heures) - Les serveurs slaves vérifient les mises à jour toutes les 6 heures.
4. Retry: 3600 secondes (1 heure) - Si un essai échoue, il va attendre 1 heure avant de réessayer.
5. Expire : 604800 secondes (1 semaine) - Les informations expirent après 1 semaine si elles ne sont pas actualisées.
6. TTL minimal : 86400 secondes (1 jour) - La durée de mise en cache minimum pour les informations de la zone.

**Serveurs de noms et Courrier**
1. Serveur de noms (NS) : `ns.l2-2.ephec-ti.be.` - Serveur autoritaire pour notre domaine.
2. Serveur de courrier (MX) : `mail.l2-2.ephec-ti.be.` avec une priorité de 10 - Serveur de messagerie pour recevoir les emails.

**Enregistrements pour le Domaine**
1. Adresse IP principale (A) : Tous (@), ns, www, et mail pointent vers 54.37.12.177, l'IP du vps de Gaetan.
2. Alias (CNAME) : www2 et dev3 sont des alias pour ns, donc ils pointent aussi vers 54.37.12.177.
3. Enregistrements de Texte (TXT) pour la Sécurité et la Certification
4. Validation de Let's Encrypt : _acme-challenge contient une clé pour prouver que vous contrôlez le domaine lors de l'émission d'un certificat SSL.
5. Politique de l'expéditeur (SPF) : Seuls les emails envoyés par le serveur MX sont valides; tous les autres sont rejetés.

**Sécurité des emails**
1. DKIM : Signature numérique pour les emails, assurant qu'ils n'ont pas été modifiés en route.
2. DMARC : Règles sur ce qu'il faut faire si un email ne passe pas les vérifications de SPF ou DKIM, ici les emails échouant ces tests sont rejetés.
Voilà une vue d'ensemble simplifiée de votre fichier de configuration DNS. Chaque partie a son but spécifique pour le bon fonctionnement et la sécurité de votre domaine.


