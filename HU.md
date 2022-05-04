# Seguimiento de la implementación de las distintas Historias de Usuario

| HU | Nombre | Estado  | Desarrollo | Testing manual | Testing automático | Comentarios |
|:---:|---|---|:---:|:---:|:---:|:---:|
| **1** | **MSG 1-1** | Desarrollada | √ | √ |   |
| **2** | **Ficheros** | Desarrollada | √ | √ |   |
| **3** | **Salas de chat** | Desarrollada | √ | √ |   |
| **4** | **Seguridad** |   |   |   |   | Gateway creado
| **5** | **Mensajes globales** | Desarrollada | √  | √ |   |
| **6** | **TT** |  Desarrollada | √  | √ |   |
| **7** | **Monitorización** | Desarrollada | √ | √ |   | 

## Criterios de aceptación

| HU | Completados | Total | % completitud |
|:---:|:---:|:---:|:---:|
| **1** | 5 | 6 | 83.33%
| **2** | 5(6) | 7 | 71.43%(85.71%)
| **3** | 11(13) | 15 | 73.33% (86.67%)
| **4** | 0 | 3 | 0.00%
| **5** | 5 | 6 | 83.33%
| **6** | 3 | 3 | 100%
| **7** | 14 | 14 | 100%
| **Total** | 43 (46) | 54 | 79.63%(85.19%)

Si un número aparece entre paréntesis implica que se ha hecho el desarrollo pero no se ha integrado con el código principal.

## ¿Qué queda pendiente?

### HU 1: Mensajes (5/6 - 83.33%)
- [ ] Ningún mensaje tarda más de 60s en llegar si el usuario está online

### HU 2: Envío de ficheros (5/7 - 71.43%)
- [ ] Tamaño máximo de 20MB
- [ ] (**DUPE**) Ningún mensaje tarda más de 60s en llegar si el usuario está online

### HU 3: Salas de chat (11/15 - 73.33%)
- [ ] Sólo los usuarios invitados pueden acceder
- [ ] Todos los mensajes están almacenados hasta que se decida borrar la sala
- [ ] (**DUPE**) Ningún mensaje tarda más de 60s en llegar si el usuario está online
- [ ] (**DUPE**) Tamaño máximo de 20MB

### HU 4: Seguridad (X/3 - X%)
- [ ] Los mensajes viajan por la red (¿externa?) cifrados.
- [ ] Los ficheros viajan por la red (¿externa?) cifrados.
- [ ] Los mensajes almacenados en el servidor están cifrados.

El gateway está creado y se

***NOTA***: Conflicto entre requisitos 2 y 4 de la hoja de Moodle. **PREGUNTAR**

### HU 5: Mensajes globales (5/6 - 83.33%)
- [ ] (**DUPE**) Ningún mensaje tarda más de 60s en llegar si el usuario está online

### HU 6: Trending topics (3/3 - 100%)
NADA

### HU 7: Monitorización (14/14 - 100%)
NADA

### Otras tareas
PTE

## Desarrollo actual

### HU 1: Mensajes (5/6 - 83.33%)
- [X] Mensajes en texto plano
- [X] Mensajes punto a punto conociendo el nombre del usuario
- [X] Notificar automáticamente del mensaje cuando se reconecta un usuario
- [X] Intercambiar mensajes con al menos 5 usuarios
- [X] Los mensajes llegan en push
- [ ] Ningún mensaje tarda más de 60s en llegar si el usuario está online

### HU 2: Envío de ficheros (5/7 - 71.43%)
- [X] Ficheros de cualquier tipo
- [ ] Tamaño máximo de 20MB
- [X] Mensajes punto a punto conociendo el nombre del usuario
- [X] Notificar automáticamente del mensaje cuando se reconecta un usuario
- [X] Intercambiar mensajes con al menos 5 usuarios
- [X] Los mensajes llegan en push
- [ ] Ningún mensaje tarda más de 60s en llegar si el usuario está online

### HU 3: Salas de chat (11/15 - 73.33%)
- [X] Creador con permiso de administración:
  - [X] Añadir usuarios a la sala
  - [X] Borrar usuarios de la sala
  - [X] Borrar la sala
- [ ] Sólo los usuarios invitados pueden acceder
- [X] Salas identificadas con URI única
- [ ] Todos los mensajes están almacenados hasta que se decida borrar la sala
- [X] Se permite el intercambio de los mensajes de tipo fichero y texto (HU 1 y 2). 
- [X] Mensajes en texto plano
- [X] Mensajes punto a punto conociendo la sala
- [X] Notificar automáticamente del mensaje cuando se reconecta un usuario
- [X] Los mensajes llegan en push
- [ ] Ningún mensaje tarda más de 60s en llegar si el usuario está online
- [X] Ficheros de cualquier tipo
- [ ] Tamaño máximo de 20MB

### HU 4: Seguridad (X/3 - X%)
- [ ] Los mensajes viajan por la red (¿externa?) cifrados.
- [ ] Los ficheros viajan por la red (¿externa?) cifrados.
- [ ] Los mensajes almacenados en el servidor están cifrados.

***NOTA***: Conflicto entre requisitos 2 y 4 de la hoja de Moodle. **PREGUNTAR**

### HU 5: Mensajes globales (5/6 - 83.33%)
- [X] Sólo mensajes de texto
- [X] Mensajes en texto plano
- [X] Notificar automáticamente del mensaje cuando se reconecta un usuario
    - [X] Mensajes globales
- [X] Los mensajes llegan en push
- [ ] Ningún mensaje tarda más de 60s en llegar si el usuario está online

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