# Arquitectura provisional (Marzo 2021)
![archProposal drawio](https://user-images.githubusercontent.com/5951744/158025328-21f4b24c-e55c-41db-854c-f785d69363d1.png)

La arquitectura propuesta es una arquitectura de microservicios basada en eventos, por lo que no hay comunicación entre dos servicios si no está involucrado el broker de mensajes (RabbitMQ previsiblemente).

# Descripción funcional de cada servicio
A continuación se listan los distintos servicios utilizados en la arquitectura previa

## Trending Topic API
**Nombre del servicio:** trending-topic-api

Este servicio es el encargado del cálculo en tiempo real de las palabras más usadas por los usuarios.

#### Descripción funcional

- Extracción de las palabras clave de un mensaje recibido por el topic X (sustantivos y verbos)
- Almacenamiento persistente de las palabras clave
- Exposición de un API con estas palabras clave

#### Descripción técnica

- Recibe peticiones vía REST y ofrece un endpoint SSE.

## Message Receiver API
**Nombre del servicio:** message-receiver-api

Servicio encargado de recibir nuevos mensajes, comprobar que sean válidos y almacenarlos en la base de datos.

#### Descripción funcional

- Al recibir un mensaje vía REST, comprobar que sea válido. En el caso de un mensaje de usuario, que éste exista (nombre). En el de la sala, que ésta exista y el usuario que envía el mensaje pertenezca a ella.
- Almacenar el mensaje en almacenamiento persistente.
- Si los pasos anteriores se ejecutan satisfactoriamente, generar un evento en la salida.

#### Descripción técnica

- El mensaje se recibe vía REST, los usuarios y salas disponibles vía topic X.
- El evento generado se escribe en el topic incoming-messages.

## Historical API
**Nombre del servicio:** message-historical-api

Servicio encargado de recuperar mensajes antiguos para una conversación punto a punto o de sala.

#### Descripción funcional

- N/A

#### Descripción técnica

- N/A

## Message Processor
**Nombre del servicio:** message-pcs

DESC

#### Descripción funcional

- N/A

#### Descripción técnica

- N/A

## Message Push API
**Nombre del servicio:** message-push-api

DESC

#### Descripción funcional

- N/A

#### Descripción técnica

- N/A

## User API
**Nombre del servicio:** user-api

DESC

#### Descripción funcional

- N/A

#### Descripción técnica

- N/A

## File API
**Nombre del servicio:** file-api

Servicio encargado de almacenar el contenido de los mensajes de tipo fichero

#### Descripción funcional

- El servicio permite enviar vía REST un fichero a almacenar y se devuelve un identificador único
- El servicio permite recuperar un fichero a través de su identificador único.

#### Descripción técnica

- N/A