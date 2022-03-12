# Topics

La arquitectura propuesta se fundamenta principalmente en eventos. Para minimizar el acoplamiento espacial y temporal, este sistema de eventos se implementa sobre un broker de mensajes RabbitMQ. A continuación se listan todas las colas necesarias.

## incoming-messages

#### Descripción

Almacena los mensajes que un cliente quiere enviar a otro cliente o a una sala de chat.

#### Esquema
```
{
    "message_type": <enum(FILE, TEXT)>,
    "content": <string>,
    "sender": <string>, //Username
    "recipient": <string>, //Username or roomname/roomid
    "recipient_type": <enum(ROOM, USER)>
}
```

## reprocess-messages

#### Descripción

Almacena los mensajes antiguos que un cliente ha solicitado recuperar. Es la función del histórico.

#### Esquema
```
{
    "message_type": <enum(FILE, TEXT)>,
    "content": <string>,
    "sender": <string>, //Username
    "recipient": <string>, //Username or roomname/roomid
    "recipient_type": <enum(ROOM, USER)>
}
```

## users

#### Descripción

Almacena eventos relacionados con:
 - Creación de usuarios y salas de chat
 - Borrado de usuarios y salas de chat
 - Asignación de usuarios a salas de chat
 - Desasignación de usuarios a salas de chat

#### Esquema
```
{
    PENDIENTE (FREDDY/GIOVANNI)
}
```

## outgoing-messages

#### Descripción

Almacena mensajes pendientes de ser leídos por un cliente, bien por que no estuviese conectado en el momento del envío o por que se hubiese solicitado su recuperación del histórico.

#### Topics
Esta cola es de tipo *topic*, con los siguientes patrones admitidos:
- user.\<name> para los mensajes que debe recibir un usuario con nombre *\<name>*.
- room.\<id>.user.\<name> para los mensajes que debe recibir el usuario *\<name>* en la sala de chat con id *\<id>*

#### Esquema
```
{
    PENDIENTE (FREDDY/GIOVANNI)
}
```