# TP 9

## 1) Woodytoys sur Swarm

Lors de ce TP, nous avons déployer woodytoys (de dubruille) en ligne, premièrement sur 1 VPS en docker compose. Nous avons donc pu ensuite regarder le temps de latence pour le chargement du site qui est très lente :
![image](https://github.com/gaggaetan/admin-II/assets/104975033/ddfb0d21-5f2a-420e-9230-842284138ced)

Nous avons ensuite déployer le woodytoys sur plusieurs VPS avec swarm (`docker stack deploy -c docker-compose.yml web`). Nous pouvons donc voir avec des docker ps que les services ses sont répartis sur les 2 VPS :

 **alois@VPS**
![image](https://github.com/gaggaetan/admin-II/assets/104975033/ac11b719-1498-4d08-898f-f2643364943b)

 **gaetan@VPS**
![image](https://github.com/gaggaetan/admin-II/assets/104975033/490d02e5-ee51-463e-8728-8671c10c36e4)

Pour ensuite nous avons retester la latence du site : 
![image](https://github.com/gaggaetan/admin-II/assets/104975033/859d096e-ce6d-4328-b7af-0430ff40edeb)
Et malheureusement celle ci n'a pas changer, on peut imaginer que le soucis de latence n'est donc pas du aux performance du VPS qui pourrait etre ralentie si tout les services sont sur un seul VPS. Mais plutôt que chaque service est juste individuellement lent. (Ce qui est le càs car nous avons indiquer dans chaque services un connexion unique qui les rend lent)

## 2) Mise en place d’une cache (redis)

Maintenant que nous savons que ce sont les services qui sont lents, nous allons ajouter une cache à ces derniers pour augmenter leur rapidité de réponse. Pour cela, nous allons utiliser Redis dans le backend. Redis conservera en cache pendant 60 secondes quel est le dernier produit demandé. Si ce produit est à nouveau demandé pendant cette période, Redis le renverra directement. Sinon, le backend fera la demande à la base de données avant de sauvegarder l'information dans Redis pendant les 60 prochaines secondes, puis il retournera l'information demandée :
``` py
import redis

r = redis.Redis(host='redis', port=6379, db=0)

@app.route('/api/products/last', methods=['GET'])
def get_last_product():
    # TODO TP9: put in cache ? cache duration ?

    cached_result = r.get("test")
    if cached_result:
        return cached_result

    last_product = woody.get_last_product()  # note: it's a very slow db query

    r.setex("test", 60, last_product)

    return f'db: {datetime.now()} - {last_product}'
```
Nous pouvons donc voir ici dans chrome, qu'à la première requête on à une latence de 15,1s et à la seconde 31ms car la l'information était déjà stoker dans la cache au niveau de API : 
![image](https://github.com/gaggaetan/admin-II/assets/104975033/842a6e10-e517-4976-9acf-f6d8bf564828)


## 3) mise en place du CDN

L'utilisation de CND permet d'utiliser des réseau de serveurs répartis géographiquement. Son objectif principal est d’accélérer la diffusion de contenu sur Internet. En utilisant un serveur proche, le contenu est livré plus rapidement, ce qui réduit la latence et améliore l’expérience de l’utilisateur.

Dans notre càs, pour gérer la répartition des requêtes vers les différents serveurs dans le monde, nous allons utiliser Gcore qui va automatiquement répartir les requêtes vers les serveurs approprier. Pour cela nous avons du créer un compte et configurer leurs service de CDN ressource, Pour ensuite ajouter dans notre Dns que chaque requête vers cdn.l2-2.ephec-ti.be soit gérer par Gcore et qu'ils les redirige vers le serveur le plus approprier.

![image](https://github.com/gaggaetan/admin-II/assets/104975033/67c555f8-78d9-457e-8c56-29df9d00ad27)

Nous avons ensuite fait en sorte que l'image de fond de page de HTML, soit gérer par ce CDN

![image](https://github.com/gaggaetan/admin-II/assets/104975033/76505af9-7172-46c2-b9cb-d1d47df425a3)


## 4) Solution pour résoudre le problème de bottleneck de la base de donnée

Solution : Mise en cache

Avantage :

* Amélioration des performances : La mise en cache permet de stocker temporairement des données fréquemment utilisées en mémoire cache, généralement plus rapide que l'accès à la base de données. Cela réduit les temps de latence des requêtes en évitant les accès répétés à la base de données, ce qui se traduit par une amélioration significative des performances globales du système. Les données étant préchargées en cache, les requêtes qui nécessitent ces données peuvent être servies plus rapidement.

Inconvénients :

* Problèmes de cohérence : L'un des principaux défis de la mise en cache est la gestion de la cohérence des données. Lorsque les données sont mises à jour dans la base de données, il est crucial de garantir que les données en cache sont également mises à jour pour éviter les incohérences. Cela peut nécessiter la mise en œuvre de mécanismes de validation et de rafraîchissement de la cache, ce qui peut ajouter de la complexité au système.
* Coût de gestion : La mise en cache nécessite des ressources supplémentaires pour la gestion de la mémoire cache, y compris l'espace mémoire et la puissance de calcul pour les opérations de mise en cache, de validation et de rafraîchissement. Cela peut entraîner une surcharge supplémentaire pour le système, en particulier dans les environnements à grande échelle.

Particularités :

* Stratégies de remplacement: Lorsque la mémoire cache atteint sa capacité maximale, des stratégies de remplacement sont nécessaires pour décider quelles données doivent être évincées de la cache pour faire de la place pour de nouvelles données. Les stratégies de remplacement les plus couramment utilisées incluent le LRU (Least Recently Used), qui supprime les données qui n'ont pas été accédées depuis longtemps, et le LFU (Least Frequently Used), qui supprime les données qui ont été accédées le moins souvent. Le choix de la stratégie de remplacement dépend souvent des caractéristiques spécifiques de l'application et des exigences de performance.
* Mise en cache distribuée : Dans les environnements distribués, la mise en cache peut être distribuée sur plusieurs nœuds pour répartir la charge et garantir une haute disponibilité. Cependant, cela introduit également des défis supplémentaires en termes de cohérence des données et de synchronisation entre les nœuds de cache. Des solutions telles que la cohérence de cache distribuée et la synchronisation asynchrone peuvent être utilisées pour résoudre ces problèmes.

# TP 10

## 1) les micro services

Nous allons maintenant implémenter des micro services dans notre configuration pour répartir la charge de nôtre API sur différentes machines plus facilement. Pour cela, nous avons tout d'abord créer 2 services API `API-1` et `API-2` notre `API-1` va servir à toutes les requêtes `API/*` , sauf les requêtes `API/products/*` qui seront gerés par notre `API-2`. Pour faire cette répartition, nous utiliserons un reverse Proxi avec Nginx et cette configuration ci : 
```
server {
  listen 8080;

  location ^~ /api/products/ {
    proxy_pass http://api-2:5000;
  }

  location /api {
    proxy_pass http://api-1:5000;
  }

  location / {
    proxy_pass http://front:80;

    # This limit has to stay because it's used to simulate a high traffic situation
    limit_rate 300k;
  }
}

```
On peut ici voir que les requêtes `/api/Product` sont rediriger vers `http://api-2:5000` (api-2 est ici le nom du service dans le docker compose), les autres requêtes pour le `/API` sont rediriger vers `http://api-1:5000` Et nous avons aussi toutes les autres requêtes qui sont rediriger vers le serveur web ici `http://front:80`

## 2) Communication Assynchrone  

Dans la configuration du API, nous pouvons améliorer sa fluidité générale pour contre balancer les pics temporaire que API pourrait avoir (surtout sur les grosses taches) utilisant RabbitMQ (=> un micro service) et aussi un micro service secondaire dédier à cette taches. Pour cela nous avons fait en sorte qu'un des chemin de API (qui est une lourde tache) va faire appel à un autre micro service qui va s'occuper de faire la lourde tache et pour balancer les pics d'utilisation de cette taches, nos allons aussi ajouter une fille d'attente avec rabbitMQ entre les deux. Notre schéma réseau se résous donc à cela :

![image](https://github.com/gaggaetan/admin-II/assets/104975033/17009894-b28e-4afa-8a05-97d945bc07e8)

Plus concrètement, nous avons dans API la requête `/api/orders/do` qui va se connecter à rabbitMQ et ajouter une demande dans la fille d'attente la demande avec les informations.
``` python
@app.route('/api/orders/do', methods=['GET'])
def create_order():
    product = request.args.get('order')
    order_id = str(uuid.uuid4())

    connection = pika.BlockingConnection(pika.ConnectionParameters(host='rabbitmq'))
    channel = connection.channel()

    channel.queue_declare(queue='order_processing')

    channel.basic_publish(exchange='', routing_key='order_processing', body=f'{order_id},{product}')

    connection.close()

    return f"Your process {order_id} / {product} has been created"
```

Ensuite, nous avons 2 micro services qui vont gérer la fille d'attente `rabbitMQ` et `process_order`. 

![image](https://github.com/gaggaetan/admin-II/assets/104975033/16b5009d-dcc5-43bc-a706-5626694b9072)

`RabbitMQ` est le micro service qui va créer la fille d'attente et gérer son fonctionnement, et `process_order` va lui récuperer ce qui à été mis dans la fille d'attente pour ensuite l'exécuter un par un. Dans le micro service `process_order` nous avons donc ce code python pour permettre la connexion à la fille d'attente de `rabbitMQ` et executer la tache lourde quand quelque chose apparait la fille d'atente:
```python
import pika
import woody
import time


def process_order():
    connection = pika.BlockingConnection(pika.ConnectionParameters(host='rabbitmq'))
    channel = connection.channel()

    channel.queue_declare(queue='order_processing')

    def callback(ch, method, properties, body):
        order_id, order = body.decode().split(',')
        status = woody.make_heavy_validation(order)
        woody.save_order(order_id, status, order)

    channel.basic_consume(queue='order_processing', on_message_callback=callback, auto_ack=True)

    print("Waiting for orders...")
    channel.start_consuming()


if __name__ == "__main__":
        process_order()
``` 


D'ailleurs, nous avons aussi fait en sorte que les micro services python (`API` + `prosses_order`) qui nécessite la connection à `rabbitMQ`, ne puisse se lancer que quand le service rabbitMQ est pret (aussi non, cela créait des erreurs du au temps de lancement de rabbitMQ même si on demandais à API de se lancer seulement après Rabbit dans le docker-compose.yml  )
``` python
def check_rabbitmq_availability():
    while True:
        try:
            connection = pika.BlockingConnection(pika.ConnectionParameters(host='rabbitmq'))
            connection.close()
            print("RabbitMQ is ready!")
            return True
        except pika.exceptions.AMQPConnectionError:
            print("RabbitMQ is not ready yet. Retrying in 5 seconds...")
            time.sleep(5)



if __name__ == "__main__":
    if check_rabbitmq_availability():

        woody.launch_server(app, host='0.0.0.0', port=5000)

```



