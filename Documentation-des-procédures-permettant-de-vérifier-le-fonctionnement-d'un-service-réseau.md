# Documentation des procédures réseau

## Vérification de l'accès au site web


**Commande:**

`ping 54.37.12.177`

**Résultat:**

![image](https://github.com/gaggaetan/admin-II/assets/146443967/fa0dab0c-c21c-49df-bcae-64d47cb03943)

**Explication:**

*    La commande ping est utilisée pour tester la connectivité réseau en envoyant des paquets ICMP à l'adresse IP spécifiée.
*    Les informations attendues incluent le temps de réponse, la taille des paquets et le pourcentage de paquets perdus, fournissant ainsi un aperçu de la qualité de la connexion réseau.

**Commande:**

`curl -I https://www.l2-2.ephec-ti.be`

**Résultat:**

![image](https://github.com/gaggaetan/admin-II/assets/146443967/4cd0dc3e-52e7-4ac6-806a-9844078a190f)

**Explication:**

*    curl est une commande utilisée pour transférer des données vers ou depuis un serveur, et avec l'option -I, elle n'affiche que les en-têtes HTTP de la réponse.
*    Cette commande vérifie l'accès au site web en envoyant une requête HTTP au serveur et en inspectant le code de réponse HTTP pour s'assurer qu'il est "200 OK", indiquant une connexion réussie.
*    Le résultat affiché contient des informations telles que le code de réponse HTTP, le type de serveur utilisé et la date de la réponse.

**Commande:**

`dig NS l2-2.ephec-ti.be`

**Résultat:**

![image](https://github.com/gaggaetan/admin-II/assets/146443967/051164fa-be74-4e81-9470-6a439ee17663)

**Explication:**

*    dig est une commande utilisée pour interroger les serveurs DNS, avec l'option NS demandant les enregistrements de serveurs de noms pour le domaine spécifié.
*    Cette commande est utile pour vérifier la configuration DNS d'un domaine en affichant les serveurs de noms associés.
*    En plus des enregistrements de serveurs de noms, le résultat fournit des détails sur le statut de la requête DNS, le nombre de requêtes et de réponses.

**Commande:**

`traceroute 54.37.15.108`

**Résultat:**

![image](https://github.com/gaggaetan/admin-II/assets/146443967/b888bbda-939b-4b23-af76-fd6d45f55e70)

**Explication:**


*    traceroute est une commande qui trace le chemin emprunté par les paquets de données vers une adresse IP spécifique.
*    Elle permet d'identifier une liste des noeuds traversés par les paquets, ce qui est utile pour diagnostiquer les éventuels problèmes de routage ou de latence.
*    Le résultat affiche une liste des sauts effectués par les paquets, montrant ainsi la route qu'ils prennent à travers le réseau jusqu'à la destination.
