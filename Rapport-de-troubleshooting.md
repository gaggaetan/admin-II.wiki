# Rapport de troubleshooting

## Explication du problème initial

Lors de la mise en place du TP 10 et de sa communication asynchrone, nous avons rencontré de soucis de communication entre le site et API. Ces soucis se sont démarquer du fait que les 2 derniers boutons du site du TP ne fonctionnait pas pour diverses raisons. Donc avant de continuer dans le TP10.2 (communication asynchrone), nous nous sommes atteler à résoudre ces soucis de connectivité qui nous était nécessaires de résoudre pour pouvoir établir une communication asynchrone avec ces boutons non fonctionnel.

## Outils utilisé pour la résolution

Pendant notre troubleshooting, nous avons majoritairement utiliser les **Inspect Tools** de Chrome qui nous permette de débugger les pages web. Parmi tous les outils que propose cette page, nous avons surtout utiliser la partie ‘network’ qui vont nous permettre d’analyser les paquets qui sont envoyer et reçu, avec leurs statuts, destination,… 

Du coter serveur, nous allons aussi utiliser les **logs** que nos container Nginx et API nous renvoie, ceux-ci contienne souvent les erreurs possible, le statuts des réponse,…
Ces deux outils seront les deux que nous utiliserons pour régler les soucis de communication entre notre API et le site en ligne que nous avons.


## Correction du problème et validation de la solution

### Une erreur de destination

Pour une petite remise en contexte, nous voila arrive au point deux du TP 10 (communication asynchrone) et pour ce TP, on nous demande de mettre le dernier bouton de notre site avec une requête asynchrone.
![image](https://github.com/gaggaetan/admin-II/assets/104975033/09834035-30a9-450e-b373-096ef35a557b)

Donc avant de commencer, nous tentons de comprendre que font ces boutons et que sont-ils sensé renvoyer ? C’est à ce moment la que nous nous rendons compte que rien ne se passait lors de leur click, c’est pourquoi nous analysons ensuite le code html et quel devrait être leur requête à API, mais tout semblais être normal, j’jusqu’au moment où l’on remarque dans les logs du serveurs qu’au final aucune requête ne n’était reçu donc aucun nouveau log apparaissait en comparaison au autres requêtes qui nous donnent toute cela :  
![image](https://github.com/gaggaetan/admin-II/assets/104975033/f5a36922-1f4b-4911-8a21-b94d2554d58f)

Apres cela, nous comprenons donc que le paquet n’arrive pas au serveur donc l’erreur est du à envois de la requête et donc de html (car il y a pas de JS dans notre site). Et la bingo 😊, en ouvrant la console on voir que la requte fait une erreur, et si nous tentons de voir plus précisément dans le panel network de Inspect tool de chrome, on voir qu’en effet, la requetté était bien envoyer mais à la mauvaise addresse :
![image](https://github.com/gaggaetan/admin-II/assets/104975033/23e1dc3a-7cf8-4b35-82c4-d41010e631ac)
 
Sans savoir pourquoi, par défaut, notre requête avait la bonne destination mais utilisait le port `8080` au lieu du port `80` qu’il devrait utiliser par défaut. Donc après quelques changements, dans html, nous forçons la requête d’utiliser le bon port pour effectuer sa requête en y mettant tout URL comme ceci : `hx-get=[http://www.l2-2.ephec-ti.be:80/api/orders/](http://www.l2-2.ephec-ti.be/api/orders/)` .

Après avoir fait ce changement, nous pouvons voir dans l’Inspect de chrome que la requête utilise enfin la bonne adresse de destination, de plus que nous pouvons enfin voir du coter serveur que la requête est bien reçue et retourné avec un statuts 200 :
![image](https://github.com/gaggaetan/admin-II/assets/104975033/2fb2bae2-53dd-4db8-b9ea-0df42e7f9d64)

# (seldric)