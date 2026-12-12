# TP 29 — RabbitMQ avec Docker

## Résultat

Le conteneur RabbitMQ est lancé avec l’interface de management disponible sur `http://localhost:15672`.

| Élément | Valeur |
|---|---|
| Conteneur | `rabbit-server` |
| Image utilisée | `rabbitmq:4.3.8-management` (image management déjà disponible localement) |
| Ports | `15672` (interface web), `5672` (AMQP) |
| Exchange | `2iteExchange` |
| Type | `direct` |
| Durabilité | Durable |
| Queue | `2iteQueue` |
| Type de queue | Classic |
| Binding | `2iteExchange` → `2iteQueue` |
| Routing key | vide |

## Message testé

```text
Hi I am Oussama from RabbitMQ WebUI
```

Le message a été publié avec succès (`routed: true`) puis récupéré depuis `2iteQueue`. La récupération a utilisé le mode `ack_requeue_true`, afin de conserver le message pour les tests.

## Commandes Docker exécutées

```bash
docker pull rabbitmq:3.12.9-management
docker run -d --hostname rabbit --name rabbit-server -p 15672:15672 -p 5672:5672 rabbitmq:3.12.9-management
```

> La version `3.12.9-management` n’a pas pu terminer son téléchargement dans l’environnement. Pour terminer le TP localement, l’image management déjà présente `rabbitmq:4.3.8-management` a été utilisée ; les étapes RabbitMQ demandées ont été exécutées avec succès.

## Accès

- URL : `http://localhost:15672`
- Username : `guest`
- Password : `guest`
