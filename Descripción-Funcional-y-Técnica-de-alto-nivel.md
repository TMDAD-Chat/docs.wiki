# Arquitectura provisional (Marzo 2021)

La arquitectura propuesta es una arquitectura de microservicios basada en eventos, por lo que no hay comunicación entre dos servicios si no está involucrado el broker de mensajes (RabbitMQ previsiblemente).

![archProposal drawio](./images/architecture.png)
![archProposal drawio2](./images/DeploymentDiagram.png)

**NOTA:** Pendiente de realizar una simplificación del diagrama siguiendo DDD.

# Descripción funcional de cada servicio
A continuación se listan los distintos servicios utilizados en la arquitectura previa

---

## Trending Topic API
**Nombre del servicio:** trending-topic-api

Este servicio es el encargado del cálculo en tiempo real de las palabras más usadas por los usuarios.

#### Descripción funcional

- Extracción de las palabras clave de un mensaje recibido por el topic X (sustantivos y verbos)
- Almacenamiento persistente de las palabras clave
- Exposición de un API con estas palabras clave

#### Descripción técnica

- Recibe peticiones vía REST y ofrece un endpoint SSE.
- Las peticiones serán válidas sólo si el usuario es un superusuario.

#### Patrones EIP

- **Pendiente**

---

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
- Los mensajes recibidos pueden ser:
  - Para otro usuario, que se deja pasar siempre.
  - Para una sala, que será válido sólo si el usuario está en esa sala.
  - Para todos los usuarios, que será válido si el usuario que lo envía es un superusuario.

#### Patrones EIP

- **Pendiente**

---
## Historical API
**Nombre del servicio:** message-historical-api

Servicio encargado de recuperar mensajes antiguos para una conversación punto a punto o de sala.

#### Descripción funcional

- Dada una petición de recuperación de N mensajes anteriores a una fecha T, extraerlos de la base de datos y encolarlos para su procesamiento posterior

#### Descripción técnica

- Las peticiones se reciben vía REST y se generan N eventos (o menos si no hay suficientes mensajes en la DB) en el topic reprocess-messages

#### Patrones EIP

- **Pendiente**

---

## Message Processor
**Nombre del servicio:** message-pcs

Servicio para realizar el procesamiento de mensajes y dejarlos preparados para ser leídos por los clientes

#### Descripción funcional

- Dado un mensaje para un receptor (otro usuario o sala de chat), lo procesa y envía a los usuarios finales. 
- En caso de ser un mensaje para un usuario, este procesamiento es simplemente reenviar lo que ha recibido.
- (1) Si el mensaje es para una sala de chat, el procesamiento es generar un mensaje para cada uno de los usuarios en esa sala.

**NOTA**: El punto (1) está pendiente de validación. Hay que probar si enviar un mensaje a un topic con múltiples consumidores permite que todos los lean y ninguno pierda su mensaje ni lo lea más de una vez. 

#### Descripción técnica

- La cola de salida será de tipo *topic*, como se describe en la wiki correspondiente a esa cola.
- El comportamiento del apartado anterior aplica a las dos colas de las que lee este servicio.

#### Patrones EIP

- Comprobante de reclamación

---

## Message Push API
**Nombre del servicio:** message-push-api

Servicio encargado de entregar a cada cliente los mensajes que necesita leer

#### Descripción funcional

- Recibido un evento representando un mensaje, lo enruta a su consumidor

#### Patrones EIP

- **Pendiente**

#### Descripción técnica

- Se dispondrá de dos endpoints lógicos, cada uno representando un consumidor concreto:
  1. Para obtener todos los mensajes punto a punto de un usuario, es decir, los recibidos por otros usuarios. (e.g. GET /messages?user={id})
  2. Para obtener todos los mensajes de un usuario en una sala de chat concreta. (e.g. GET /messages?user={id}&room={room}))

#### Patrones EIP

- **Pendiente**

---

## User API
**Nombre del servicio:** user-api

Servicio encargado de gestionar usuarios y salas de chat.

#### Descripción funcional

- El servicio permite
  - Crear usuario
  - Borrar usuario
  - Crear sala de chat
  - Borrar sala de chat
  - Asignar usuario a sala

#### Descripción técnica

- Cualquier operación realizada genera un evento en el topic de usuarios.

#### Patrones EIP

- **Pendiente**

---

## File API
**Nombre del servicio:** file-api

Servicio encargado de almacenar el contenido de los mensajes de tipo fichero

#### Descripción funcional

- El servicio permite enviar vía REST un fichero a almacenar y se devuelve un identificador único
- El servicio permite recuperar un fichero a través de su identificador único.

#### Descripción técnica

- N/A

#### Patrones EIP

- **Pendiente**

---