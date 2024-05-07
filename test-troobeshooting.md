# Rapport de troubleshooting

## Explication du problème initial

Lors de la mise en place du TP 10 et de sa communication asynchrone, nous avons rencontré de soucis de communication entre le site et API. Ces soucis se sont démarquer du fait que les 2 derniers boutons du site du TP ne fonctionnait pas pour diverses raisons. Donc avant de continuer dans le TP10.2 (communication asynchrone), nous nous sommes atteler à résoudre ces soucis de connectivité qui nous était nécessaires de résoudre pour pouvoir ensuite établir une communication asynchrone avec ces boutons.

## Outils utilisé pour la résolution

Pendant notre troubleshooting, nous avons majoritairement utiliser les **Inspect Tools** de Chrome qui nous permette de débugger les pages web. Parmis tous les outils que propose cette page, nous avons majoritairement utiliser la partie ‘network’ qui vont nous permettre d’analyser les paquets qui sont envoyer et reçu, avec leurs statuts, destination, data,… 

Du coter serveur, nous allons aussi utiliser les **logs** que nos container Nginx et API nous renvoie, ceux-ci contienne souvent les erreurs possible, le statuts des réponses,…

Ces deux outils seront ceux que nous avons majoritairement utiliser pour régler les soucis de communications entre le site et notre API en ligne que nous avons.

## Correction du problème et validation de la solution

### Une erreur de destination

Pour une petite remise en contexte, nous voila arrive au point deux du TP 10 (communication asynchrone) et pour ce TP, on nous demande d'appliquer une communication asynchrone au niveau de API avec un container espérer pour ces deux boutons :
![image](https://github.com/gaggaetan/admin-II/assets/104975033/09834035-30a9-450e-b373-096ef35a557b)

Donc avant de commencer, nous tentons de comprendre que font ces boutons et que sont-ils sensé renvoyer ? C’est à ce moment la que nous nous rendons compte que rien ne se passait lors de leur click, c’est pourquoi nous analysons ensuite le code html et quel devrait être leur effet ? Ceux ci devait envoyer une requête à API, et leur code paraissait normal, jusqu’au moment où en analysant les logs du serveurs de API, on à remarquer qu’aucune requête ne n’était reçue donc aucun nouveau log apparaissait en comparaison au autres requêtes qui nous donnent cela :  
![image](https://github.com/gaggaetan/admin-II/assets/104975033/f5a36922-1f4b-4911-8a21-b94d2554d58f)

Apres cela, nous comprenons donc que le paquet n’arrive pas au serveur et que donc l’erreur est du à l'envois de la requête et donc de html (car il y a pas de JS dans notre site). Et la bingo 😊, en ouvrant la console on voir que la requête fait une erreur, et si nous tentons de voir plus précisément dans le panel network de Inspect Tools de chrome, on voir qu’en effet, la requeté était bien envoyer mais à la mauvaise adresse ce qui créait cette erreur :
![image](https://github.com/gaggaetan/admin-II/assets/104975033/23e1dc3a-7cf8-4b35-82c4-d41010e631ac)
 
Sans savoir pourquoi, par défaut, notre requête avait le bon domaine mais utilisait le port `8080` au lieu du port `80` qu’il devrait utiliser par défaut. Donc après quelques changements, dans html, nous forçons la requête d’utiliser le bon port pour effectuer sa requête en y mettant tout URL comme ceci : `hx-get=[http://www.l2-2.ephec-ti.be:80/api/orders/](http://www.l2-2.ephec-ti.be/api/orders/)` .

Après avoir fait ce changement, nous pouvons voir dans l’Inspect de chrome que la requête utilise enfin la bonne adresse de destination, de plus que nous pouvons enfin voir du coter serveur que la requête est bien reçue et retourné avec un statuts 200 :
![image](https://github.com/gaggaetan/admin-II/assets/104975033/2fb2bae2-53dd-4db8-b9ea-0df42e7f9d64)


### Un soucis de partage de data dans les requêtes 

Une fois cette résolution effectuer, nous pouvons enfin retenter de comprendre le fonctionnement des 2 boutons utile pour effectuer le TP10.2. Dans un premier temps nos avons le premier bouton `oder product` sur le quel on peut rajouter un paramètre dans ce cas-ci `tet` et ce bouton va nous répondre avec  orderID dans une jolie phrase :
![image](https://github.com/gaggaetan/admin-II/assets/104975033/47a70003-0fc0-4955-85cd-22160619a3b0)

 
Jusqu’ici on peut penser qu’il y a pas eu de soucis et qu’on peut donc passer au second bouton. Après un peu de compréhension , on peut comprendre que le second boutons à besoin comme paramètre l’OrderID rendu précédemment et qu’en réponse on est sensé retrouver oderID et le statuts de la commande dans la base de donné, qui dans notre cas à l'air de générer un petit soucis : 
![image](https://github.com/gaggaetan/admin-II/assets/104975033/04e9c605-19cd-4cbe-a74a-5016ae9793cc) 

Nous pouvons donc imaginer ici un soucis avec la seconde requête.

Mais après de nombreuse analyse du code,  des requetés,… . Nous décidons de repartir de 0 avec le premier bouton et de commencer par vérifier la transmission du paramètres dans sa requêtes et de les afficher au niveau de API une fois reçu. C’est à ce moment ci, que nous nous rendons compte que API n'arrive pas à récupérer le paramètre de la requête et vu que ce paramètre n'impacte pas son retour au niveau de API ce qui nous fait croire que tout s'est bien passé.

Après des recherches dans html, API et comment les autres requêtes de la page font passer des paramètres et les récupère au niveau de API, on à constater (dans Inspect network) qu'aucun paramètre n’était envoyer dans la requête comparer à d’autres requêtes de la page qui utilise des paramètre où l'on peut les voir dans le Inspect network de chrome :

![image](https://github.com/gaggaetan/admin-II/assets/104975033/496911d2-1169-4dca-9cbb-47975da99f55)

 --------------------------------
Et dans notre requête nous avons pas l’onglet payload avec le paramètre ce qui nous montre que nos paramètres ne sont pas envoyer dans la requête. On à pu résoudre cela en corrigeant html qui contenais une erreur et la voici : ` hx-include="[order_id='order_id']"` => `hx-include="[name='order']"`
Apres cette correction, on à pu voir que les paramètres s'envoyais correctement:
![image](https://github.com/gaggaetan/admin-II/assets/104975033/aac9af71-bf6b-4662-9564-738f3fae8094)

 
Maintenant que l’information se trouve bien dans la requête, on devrait voir si API la reçoit bien ? Malheureusement non, car celui-ci va tenter de récupérer l’information en parametre avec le nom `product` avec ce bout de code : `product = request.args.get('product')` alors que comme vous pouvez voir dans l’image ci-dessus le nom du paramete est plutôt order. Une fois ce soucis régler avec ceci : `product = request.args.get(‘order’)`

Et pour être sur que tout est bien régler, on va faire en sorte que API renvoie le paramètre dans sa réponse en plus de ce qu’il envoie habituellement en signe de vérification voila donc notre code final au niveau de API : 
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

## La conclusion

En conclusion, réalisant que le site avait des soucis de connectivité avec notre API à certains niveau nécessaire pour le TP10.2 (connexion asynchrone), nous avons décidé de résoudre ces soucis avant de nous lancer dans cette partie du TP pour partir sur de bonne bases. Nous nous sommes beaucoup aider de la fonctionnalité Inspect de chrome et plus précisément de son analyse de paquets envoyer/reçu. En plus de cela, les logs de nos container nginx et de API, nous ont fortement aider à résoudre ce soucis. Une fois le tout régler, nous voilà enfin prêt à continuer le TP.
