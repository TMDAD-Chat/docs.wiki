# Seguimiento de la implementación de las distintas Historias de Usuario

| HU | Nombre | Estado  | Desarrollo | Testing manual | Testing automático | Comentarios |
|:---:|---|---|:---:|:---:|:---:|:---:|
| **1** | **MSG 1-1** | Desarrollada | √ | √ |   |
| **2** | **Ficheros** | Desarrollada | √ | √ |   |
| **3** | **Salas de chat** | Desarrollada | √ | √ |   |
| **4** | **Seguridad** |  Desarrollada | √  | √ |   | Gateway creado
| **5** | **Mensajes globales** | Desarrollada | √  | √ |   |
| **6** | **TT** |  Desarrollada | √  | √ |   |
| **7** | **Monitorización** | Desarrollada | √ | √ |   | 

## Criterios de aceptación

| HU | Completados | Total | % completitud |
|:---:|:---:|:---:|:---:|
| **1** | 6 | 6 | 100%
| **2** | 7 | 7 | 100%
| **3** | 15 | 15 | 100%
| **4** | 3 | 3 | 100%
| **5** | 6 | 6 | 100%
| **6** | 3 | 3 | 100%
| **7** | 14 | 14 | 100%
| **Total** | 54 | 54 | 100%

Si un número aparece entre paréntesis implica que se ha hecho el desarrollo pero no se ha integrado con el código principal.

## Desarrollo actual

### HU 1: Mensajes (6/6 - 100%)
- [X] Mensajes en texto plano
- [X] Mensajes punto a punto conociendo el nombre del usuario
- [X] Notificar automáticamente del mensaje cuando se reconecta un usuario
- [X] Intercambiar mensajes con al menos 5 usuarios
- [X] Los mensajes llegan en push
- [X] Ningún mensaje tarda más de 60s en llegar si el usuario está online

### HU 2: Envío de ficheros (7/7 - 100%)
- [X] Ficheros de cualquier tipo
- [X] Tamaño máximo de 20MB
- [X] Mensajes punto a punto conociendo el nombre del usuario
- [X] Notificar automáticamente del mensaje cuando se reconecta un usuario
- [X] Intercambiar mensajes con al menos 5 usuarios
- [X] Los mensajes llegan en push
- [X] Ningún mensaje tarda más de 60s en llegar si el usuario está online

### HU 3: Salas de chat (15/15 - 100%)
- [X] Creador con permiso de administración:
  - [X] Añadir usuarios a la sala
  - [X] Borrar usuarios de la sala
  - [X] Borrar la sala
- [X] Sólo los usuarios invitados pueden acceder
- [X] Salas identificadas con URI única
- [X] Todos los mensajes están almacenados hasta que se decida borrar la sala
- [X] Se permite el intercambio de los mensajes de tipo fichero y texto (HU 1 y 2). 
- [X] Mensajes en texto plano
- [X] Mensajes punto a punto conociendo la sala
- [X] Notificar automáticamente del mensaje cuando se reconecta un usuario
- [X] Los mensajes llegan en push
- [X] Ningún mensaje tarda más de 60s en llegar si el usuario está online
- [X] Ficheros de cualquier tipo
- [X] Tamaño máximo de 20MB

### HU 4: Seguridad (3/3 - 100%)
- [X] Los mensajes viajan por la red (¿externa?) cifrados.
- [X] Los ficheros viajan por la red (¿externa?) cifrados.
- [X] Los mensajes almacenados en el servidor están cifrados.

### HU 5: Mensajes globales (6/6 - 100%)
- [X] Sólo mensajes de texto
- [X] Mensajes en texto plano
- [X] Notificar automáticamente del mensaje cuando se reconecta un usuario
    - [X] Mensajes globales
- [X] Los mensajes llegan en push
- [X] Ningún mensaje tarda más de 60s en llegar si el usuario está online

### HU 6: Trending topics (3/3 - 100%)
- [X] Análisis en tiempo real de todos los mensajes
- [X] Generación de una lista de temas o palabras tendencia en tiempo real
- [X] Actualización en tiempo real de las tendencias

### HU 7: Monitorización (14/14 - 100%)
- [X] Generar en tiempo real indicadores de monitorización
  - [X] Número de chats activos
  - [X] Número de usuarios online
  - [X] Mensajes intercambiados por minuto
  - [X] Bytes intercambiados por minuto
  - [X] RabbitMQ
  - [X] PostgreSQL
- [X] Visualización en un dashboard de administración
  - [X] Número de chats activos
  - [X] Número de usuarios online
  - [X] Mensajes intercambiados por minuto
  - [X] Bytes intercambiados por minuto
  - [X] RabbitMQ
  - [X] PostgreSQL