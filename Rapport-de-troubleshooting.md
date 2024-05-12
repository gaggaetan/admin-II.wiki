# Rapport de troubleshooting

## Explication du problème initial

Lors de la mise en place du TP 10 et de sa communication asynchrone, nous avons rencontré des soucis de communication entre le site et l'API. Ces soucis se sont manifestés par le fait que les 2 derniers boutons du site du TP ne fonctionnaient pas pour diverses raisons. Ainsi, avant de poursuivre avec le TP10.2 (communication asynchrone), nous nous sommes attelés à résoudre ces problèmes de connectivité, nécessaires pour établir par la suite une communication asynchrone avec ces boutons.


## Outils utilisé pour la résolution

Pendant notre troubleshooting, nous avons principalement utilisé les **inspect tools** de Chrome, qui nous ont permis de déboguer les pages web. Parmi tous les outils disponibles sur cette page, nous avons principalement utilisé la section "Réseau", qui nous a permis d'analyser les paquets envoyés et reçus, avec leurs statuts, destinations, données, etc.

Côté serveur, nous avons également utilisé les **logs** renvoyés par nos conteneurs Nginx et API, qui contiennent souvent les erreurs possibles ainsi que les statuts des réponses.

Ces deux outils ont été ceux que nous avons principalement utilisés pour résoudre les problèmes de communication entre le site et notre API en ligne.

## Correction du problème et validation de la solution

### Une erreur de destination

Pour une petite mise en contexte, nous en sommes arrivés au point deux du TP 10 (communication asynchrone), où nous sommes invités à mettre en œuvre une communication asynchrone au niveau de l'API à l'aide d'un conteneur dédié pour ces deux boutons :
![image](https://github.com/gaggaetan/admin-II/assets/104975033/09834035-30a9-450e-b373-096ef35a557b)

Donc, avant de commencer, nous avons cherché à comprendre la fonctionnalité de ces boutons et ce qu'ils étaient censés renvoyer. C'est à ce moment-là que nous avons réalisé que rien ne se produisait lorsqu'ils étaient cliqués. Nous avons alors analysé le code HTML pour déterminer quel devrait être leur effet. Ils étaient censés envoyer une requête à l'API, et leur code semblait normal. Cependant, en examinant les logs du serveur de l'API, nous avons remarqué qu'aucune requête n'était reçue, contrairement aux autres requêtes qui généraient des logs :  
![image](https://github.com/gaggaetan/admin-II/assets/104975033/f5a36922-1f4b-4911-8a21-b94d2554d58f)

Après cela, nous avons compris que le paquet n'arrivait pas au serveur, ce qui signifiait que l'erreur était liée à l'envoi de la requête, et donc au code HTML (car il n'y avait pas de JavaScript sur notre site). Et là, bingo 😊, en ouvrant la console, nous avons vu que la requête générée une erreur. En essayant de voir plus précisément dans le panneau "Réseau" des Outils de l'inspecteur de Chrome, nous avons constaté qu'en effet, la requête était bien envoyée mais à la mauvaise adresse, ce qui causait cette erreur :
![image](https://github.com/gaggaetan/admin-II/assets/104975033/23e1dc3a-7cf8-4b35-82c4-d41010e631ac)

Sans comprendre pourquoi, par défaut, notre requête avait le bon domaine mais utilisait le port `8080` au lieu du port `80` qu'il aurait dû utiliser par défaut. Donc, après quelques modifications dans le code HTML, nous avons forcé la requête à utiliser le bon port pour effectuer sa requête en spécifiant l'URL de cette manière : `hx-get=[http://www.l2-2.ephec-ti.be:80/api/orders/](http://www.l2-2.ephec-ti.be/api/orders/)` .

Après avoir effectué cette modification, nous avons pu constater dans l'Inspecteur de Chrome que la requête utilise enfin la bonne adresse de destination. De plus, du côté du serveur, nous avons enfin pu observer que la requête était correctement reçue et traitée, avec un statut 200 :
![image](https://github.com/gaggaetan/admin-II/assets/104975033/2fb2bae2-53dd-4db8-b9ea-0df42e7f9d64)

### Un soucis de partage de data dans les requêtes 

Une fois cette résolution effectuée, nous avons enfin pu reprendre notre compréhension du fonctionnement des 2 boutons nécessaires pour effectuer le TP10.2. Pour commencer, nous avons le premier bouton `order product` sur lequel nous pouvons ajouter un paramètre, dans ce cas-ci `tet`. Ce bouton devrait nous répondre avec l'ID de commande dans une phrase bien formulée :
![image](https://github.com/gaggaetan/admin-II/assets/104975033/47a70003-0fc0-4955-85cd-22160619a3b0)

Jusqu'ici, on pourrait penser qu'il n'y a pas eu de problème et que nous pouvons donc passer au second bouton. Après un peu de compréhension, on peut comprendre que le second bouton a besoin comme paramètre l'OrderID retourné précédemment, et en réponse, nous devrions retrouver l'OrderID et le statut de la commande dans la base de données, ce qui semble poser un petit souci dans notre cas :
![image](https://github.com/gaggaetan/admin-II/assets/104975033/04e9c605-19cd-4cbe-a74a-5016ae9793cc) 

Nous pouvons donc imaginer ici un soucis avec la seconde requête.

Mais après de nombreuses analyses du code, des requêtes, etc., nous avons décidé de repartir de zéro avec le premier bouton et de commencer par vérifier la transmission des paramètres dans sa requête, puis de les afficher au niveau de l'API une fois reçus. C'est à ce moment-là que nous nous sommes rendu compte que l'API n'arrivait pas à récupérer le paramètre de la requête. Étant donné que ce paramètre n'impactait pas son retour au niveau de l'API, cela nous a fait croire que tout s'était bien passé.

Après des recherches dans le code HTML, dans l'API et sur la manière dont les autres requêtes de la page transmettent des paramètres et les récupèrent au niveau de l'API, nous avons constaté (dans l'Inspecteur réseau) qu'aucun paramètre n'était envoyé dans la requête, contrairement à d'autres requêtes de la page qui utilisent des paramètres, et où nous pouvons les voir dans l'Inspecteur réseau de Chrome :

![image](https://github.com/gaggaetan/admin-II/assets/104975033/496911d2-1169-4dca-9cbb-47975da99f55)

Et dans notre requête, nous n'avions pas l'onglet "Payload" avec le paramètre, ce qui indique que nos paramètres ne sont pas envoyés dans la requête. Nous avons pu résoudre cela en corrigeant une erreur dans le code HTML, la voici :` hx-include="[order_id='order_id']"` => `hx-include="[name='order']"`
Apres cette correction, on à pu voir que les paramètres s'envoyaient correctement:
![image](https://github.com/gaggaetan/admin-II/assets/104975033/aac9af71-bf6b-4662-9564-738f3fae8094)

Maintenant que l'information se trouve bien dans la requête, nous devrions vérifier si l'API la reçoit correctement. Malheureusement, ce n'est pas le cas, car celle-ci tente de récupérer l'information en paramètre avec le nom `product` à l'aide de ce bout de code :`product = request.args.get('product')`. Alors que, comme vous pouvez le voir dans l'image ci-dessus, le nom du paramètre est plutôt `order`. Une fois ce problème résolu avec ceci : `product = request.args.get(‘order’)`

Pour être sûr que tout est bien réglé, nous allons faire en sorte que l'API renvoie le paramètre dans sa réponse en plus de ce qu'elle envoie habituellement, à des fins de vérification. Voici donc notre code final au niveau de l'API :
```python
@app.route('/api/orders/do', methods=['GET'])
def create_order():
    product = request.args.get('order')
    order_id = str(uuid.uuid4())
    process_order(order_id, product)
    return f"Your process {order_id} / {product} has been created"
```
Et la réponse sur le site est :
![image](https://github.com/gaggaetan/admin-II/assets/104975033/09b39e52-8292-49c3-985a-cbe59ba88ff8)


Et bingo, nous sommes maintenant sur que le passage du paramètre dans la requête fonctionne correctement et que API sait bien la lire pour la renvoyer. 

On va donc effectuer ces mêmes manipulations au second Button pour le rendre fonctionnel.

Et nous voilà avec 2 boutons fonctionnelle avec des requêtes cohérentes et un passage des bons paramètre

## Une analyse Wireshrark 

Maintenant que tout est résolu, nous pouvons également analyser les paquets envoyés dans Wireshark :
![image](https://github.com/gaggaetan/admin-II/assets/104975033/1aa53fd8-1e28-4d29-8a92-41b920e9d530)

Nous pouvons voir ici les deux requêtes avec leurs réponses. Chacune de ces requêtes correspond à un des boutons pressés sur le site, et chacune a été exécutée avec succès, comme le montre le code de statut 200.

Pour voir plus en détails les informations qui ont été partagée, nous pouvons suivre la trace et voir les échanges :
![image](https://github.com/gaggaetan/admin-II/assets/104975033/272862fc-f773-410c-a8ca-c9e86926ba03)

En rouge nous avons les requêtes et en bleu la réponse, dans les requêtes, nous avons à chaque fois un `GET` vers la destination (qui contient aussi le paramètre transmis) (=> fluoté en jaune) . Et dans les réponses nous pouvons voir que la réponse s'y retrouve à la fin (=> fluoté en jaune).

## La conclusion

En conclusion, conscient des problèmes de connectivité entre le site et notre API à certains niveaux nécessaires pour le TP10.2 (communication asynchrone), nous avons pris la décision de résoudre ces problèmes avant de nous lancer dans cette partie du TP, afin de partir sur de bonnes bases. Nous avons largement utilisé la fonctionnalité d'inspection de Chrome, en particulier son analyse des paquets envoyés/reçus. De plus, les logs de nos conteneurs nginx et de l'API nous ont grandement aidés à résoudre ces problèmes. Une fois tout réglé, nous sommes enfin prêts à continuer le TP.
