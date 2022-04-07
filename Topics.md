# Topics

La arquitectura propuesta se fundamenta principalmente en eventos. Para minimizar el acoplamiento espacial y temporal, este sistema de eventos se implementa sobre un broker de mensajes RabbitMQ. A continuación se listan todas las colas necesarias.

## incoming-messages

#### Descripción

Almacena los mensajes que un cliente quiere enviar a otro cliente o a una sala de chat.

#### Patrones
 - Mensaje datos
 - Canal pub-sub
 - Canal con tipo de dato

#### Esquema
```
{
    "messages: [
        {
            "message_type": <enum(FILE, TEXT)>,
            "content": <string>,
            "sender": <string>, //Username
        }
    ]
    "recipient": <string>, //Username or roomname/roomid
    "recipient_type": <enum(ROOM, USER)>,
    "request_id": <uuid>
}
```

## reprocess-messages

#### Descripción

Almacena los mensajes antiguos que un cliente ha solicitado recuperar. Es la función del histórico.

#### Patrones
 - Mensaje datos
 - Canal punto a punto
 - Canal con tipo de dato

#### Esquema
```
{
    "messages: [
        {
            "message_type": <enum(FILE, TEXT)>,
            "content": <string>,
            "sender": <string>, //Username
        }
    ]
    "recipient": <string>, //Username or roomname/roomid
    "recipient_type": <enum(ROOM, USER)>,
    "request_id": <uuid>
}
```

## user-events

#### Descripción

Almacena eventos relacionados con:
 - Creación de usuarios y salas de chat
 - Borrado de usuarios y salas de chat
 - Asignación de usuarios a salas de chat
 - Desasignación de usuarios a salas de chat

#### Patrones
 - Mensaje evento
 - Canal pub-sub
 - Canal con tipo de dato

#### Esquema
```
{
    "subject": <string>, // Username or room id (main entity of the event)
    "event": <EventType: ADD_USER, DELETE_USER, ADD_ROOM, DELETE_ROOM, ADD_USER_TO_ROOM, REMOVE_USER_FROM_ROOM>,
    "argument": <string> // external action of the event (username)
}
```

## outgoing-messages

#### Descripción

Almacena mensajes pendientes de ser leídos por un cliente, bien por que no estuviese conectado en el momento del envío o por que se hubiese solicitado su recuperación del histórico.

#### Patrones
 - Mensaje datos
 - Canal publicación-suscripción
 - Canal con tipo de dato

#### Topics
Esta cola es de tipo *topic*, con los siguientes patrones admitidos:
- user.\<name> para los mensajes que debe recibir un usuario con nombre *\<name>*.
- room.\<id> para los mensajes que deben recibir los usuarios en la sala de chat con id *\<id>*

#### Esquema
```
{
    "messages: [
        {
            "message_type": <enum(FILE, TEXT)>,
            "content": <string>,
            "sender": <string>, //Username
        }
    ]
    "recipient": <string>, //Username or roomname/roomid
    "recipient_type": <enum(ROOM, USER)>,
    "request_id": <uuid>
}
```

## old-message-requests

#### Descripción

Esta cola almacena peticiones de reenvío de mensajes antíguos.

#### Patrones
 - Mensaje petición respuesta
 - Canal punto a punto
 - Canal con tipo de dato

#### Esquema
```
{
    "recipient": <string>, //Username or roomname/roomid
    "recipient_type": <enum(ROOM, USER)>,
    "request_id": <uuid>,
    "since": <date> //When to start retrieving messages
}
```