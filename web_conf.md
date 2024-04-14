# Configuration Web 
![nginx conf](https://i.ibb.co/z2ng5rw/Screenshot-17.png)

## Configuration Globale
1. **events {}:** Bloc pour configurer des paramètres qui affectent la gestion des connexions au niveau du serveur, ici vide, ce qui implique l'utilisation des paramètres par défaut.
2. **http { ... }:** Bloc pour configurer les paramètres HTTP, y compris les logs, les chemins des certificats SSL et les configurations spécifiques aux serveurs.

## Paramètres de Log
1. **log_format log_per_virtualhost '...':** Définit un format personnalisé pour les logs. Ce format inclut le nom de l’hôte, l’adresse IP du client, la date, le statut HTTP, la requête complète, et la taille du corps de la réponse.
2. **access_log /dev/stdout log_per_virtualhost:** Enregistre les logs d'accès selon le format défini précédemment et les dirige vers la sortie standard (affichage console).

## Configuration SSL
1. **ssl_certificate et ssl_certificate_key:** Chemins vers le certificat SSL et la clé privée utilisés pour sécuriser les communications HTTPS.

## Serveurs Virtuels

### Serveur HTTP / HTTPS pour www.l2-2.ephec-ti.be

**Écoute sur le port 80 (HTTP):**
* Redirige toutes les requêtes HTTP vers HTTPS en utilisant le statut de redirection 301 + https://...

**Écoute sur le port 443 (HTTPS):**
* Sert des fichiers statiques depuis /var/www/html/www/.
* Index sur index.html. * Gère les requêtes PHP via fastcgi_pass en redirigeant ces requêtes vers un interpréteur PHP écoutant sur le port 9000.

***

### Serveur HTTP www2.l2-2.ephec-ti.be

**Écoute sur le port 80 (HTTP):**
* Sert des fichiers statiques depuis /var/www/html/www2/.
* Index sur index.html.
* Serveur HTTPS pour www2.l2-2.ephec-ti.be.

***

### Serveur HTTPS pour dev3.l2-2.ephec-ti.be

**Écoute sur le port 443 (HTTPS):**
* Redirige toutes les requêtes vers un serveur backend sur l'adresse IP 54.37.12.177 au port 3000.
* Utilise des en-têtes pour gérer correctement l'adresse IP du client et le protocole utilisé dans la requête originale.

# Résumé
Ce fichier de configuration NGINX :

* Gère la redirection sécurisée de HTTP vers HTTPS pour www.lx-y.ephec-ti.be.
* Sert des contenus statiques et dynamiques pour différents sous-domaines.
* Utilise des certificats Let’s Encrypt pour HTTPS.
* Redirige certaines requêtes vers un backend spécifique, utile pour les architectures microservices ou lorsque certaines parties de votre application sont gérées par différents serveurs ou technologies.
* Cela permet de garantir que votre infrastructure web est sécurisée, performante et bien organisée, avec une gestion claire des différents types de contenu et des protocoles de communication.