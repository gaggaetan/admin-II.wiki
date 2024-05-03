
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