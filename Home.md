# API Nodepop

Esta API proporciona servicios a una app (API) de venta de artículos de segunda mano, llamada Nodepop. Con esta API se comunicará tanto la app versión iOS y como la versión Android.

## Versión Actual

0.0.1 Estable

### Características

- Esta API sólo devuelve anuncios a usuarios registrados.
- El API permite tanto buscar anuncios como poner filtros por varios criterios.
- El API guarda todos los tokens de push, para poder enviar notificaciones a todos los usuarios de la app (anónimos o registrados), o a un usuario registrado concreto usando su ID.
- Esta versión solamente registra token de push de los sistemas de Google (GCM) o Apple (APNS).
- El acceso al API se hace con autenticación, usando JWT (JSON Web Token).
- El API será utilizado especificando el idioma del usuario en cada petición. No obstante, lo único que el API devuelve traducido al lenguaje del usuario son los mensajes de error.
- Los tags identificativos del tipo de anuncio se tratan siempre en inglés, no se traducen.

## Servicios proporcionados
- [**Registro** (nombre, email, contraseña)](https://github.com/enanibus/nodepop/wiki/registro)
- [**Autenticación** (email, contraseña)](https://github.com/enanibus/nodepop/wiki/autenticaci%C3%B3n)
- [**Lista de anuncios** (paginada, con filtros de búsqueda)](https://github.com/enanibus/nodepop/wiki/lista-de-anuncios)
- [**Guardar token de push** (para notificaciones push)](https://github.com/enanibus/nodepop/wiki/guardar-pushtoken)
- [**Lista de tags existentes** (categorías de anuncios)](https://github.com/enanibus/nodepop/wiki/lista-de-tags)

## Acceso
- Todo el acceso al API se realiza sobre HTTP, sobre la url http://localhost:3000
- Todos los datos son recibidos en formato JSON.
- El API sólo utiliza métodos GET y POST.

**Listas de recursos**
- Por defecto, cuando se solicita una lista de recursos, no se devuelven la totalidad de los existentes. 

**Recurso concreto**
- Por defecto, cuando se solicita un recurso concreto, se devuelven la totalidad de sus atributos. 
    
## Parámetros
- Muchos de los métodos ofrecidos tienen parámetros opcionales. 
- Para peticiones GET, se pasan los parámetros con un objeto HTTP query:

    `curl http://localhost:3000/api/v1/anuncios?precio=50-&includeTotal=true`

- Para peticiones POST, los parámetros no incluidos en la URL deben ser pasados como Content-Type: application/x-www-form-urlencoded en el cuerpo de la petición.

## Endpoint
Se puede acceder con el método GET a la url `http://localhost:3000` para obtener un link de acceso a los servicios proporcionados por el API.
## Errores

## HTTP

## Autenticación

## Paginación

## Límites de acceso
En esta versión no se especifican límites de peticiones al API.

