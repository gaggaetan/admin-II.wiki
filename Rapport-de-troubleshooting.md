# Rapport de troubleshooting

## Explication du problème initial

Lors de la mise en place du TP 10 et de sa communication asynchrone, nous avons rencontré de soucis de communication entre le site et API. Ces soucis se sont démarquer du fait que les 2 derniers boutons du site du TP ne fonctionnait pas pour diverses raisons. Donc avant de continuer dans le TP10.2 (communication asynchrone), nous nous sommes atteler à résoudre ces soucis de connectivité qui nous était nécessaires de résoudre pour pouvoir établir une communication asynchrone avec ces boutons non fonctionnel.

## Outils utilisé pour la résolution

Pendant notre troubleshooting, nous avons majoritairement utiliser les **Inspect Tools** de Chrome qui nous permette de débugger les pages web. Parmi tous les outils que propose cette page, nous avons surtout utiliser la partie ‘network’ qui vont nous permettre d’analyser les paquets qui sont envoyer et reçu, avec leurs statuts, destination,… 

Du coter serveur, nous allons aussi utiliser les **logs** que nos container Nginx et API nous renvoie, ceux-ci contienne souvent les erreurs possible, le statuts des réponse,…
Ces deux outils seront les deux que nous utiliserons pour régler les soucis de communication entre notre API et le site en ligne que nous avons.


# (alo)

# (seldric)