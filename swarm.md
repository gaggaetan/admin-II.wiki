# TP9

## 1 Woodytoys sur Swarm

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

## 2 Mise en place d’une cache (redis)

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


## 3 mise en place du CDN
l'utilisation de CND permet 

![image](https://github.com/gaggaetan/admin-II/assets/104975033/67c555f8-78d9-457e-8c56-29df9d00ad27)

![image](https://github.com/gaggaetan/admin-II/assets/104975033/76505af9-7172-46c2-b9cb-d1d47df425a3)





