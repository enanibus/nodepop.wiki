# API Nodepop

Esta API proporciona servicios a una app (API) de venta de artículos de segunda mano, llamada Nodepop. Con esta API se comunicará la app tanto en versión iOS como en versión Android.

## Versión Actual

`0.0.1 Estable`

### Características

- Esta API sólo devuelve anuncios a usuarios registrados.
- El API permite tanto buscar anuncios como poner filtros por varios criterios.
- El API guarda todos los tokens de push, para poder enviar notificaciones a todos los usuarios de la app (anónimos o registrados), o a un usuario registrado concreto usando su ID.
- Esta versión solamente registra token de push de los sistemas de Google (GCM) o Apple (APNS).
- El acceso al API se hace con autenticación, usando JWT (JSON Web Token).
- Los lenguajes soportados por el API en esta versión son inglés (en), por defecto y español (es). 
- El API será utilizado especificando el idioma del usuario en cada petición -por defecto, inglés (en)-; no obstante, **lo único que el API devuelve traducido al lenguaje del usuario son los mensajes de error**.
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

    `http://localhost:3000/api/v1/anuncios?precio=50-&includeTotal=true`

- Para peticiones POST, los parámetros no incluidos en la URL deben ser pasados como `Content-Type: application/x-www-form-urlencoded` en el cuerpo de la petición.

## Endpoint
Se puede acceder con el método GET a la url `http://localhost:3000` para obtener un link de acceso a los servicios proporcionados por el API.

## Errores
- El API será utilizado especificando el idioma del usuario en cada petición. 
- El API devuelve traducido al lenguaje del usuario los mensajes de error. 
- Se utilizan los siguientes status code HTTP: 400, 401, 403, 404 y 500.

## HTTP
- `GET`: para consulta de recursos
- `POST`: para creación de recursos


## Autenticación
- Se realiza con `JSON Web Token`.
    `http://localhost:3000/api/v1/usuarios/authenticate&lang=es&token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.dwqLO`

## Paginación
- Si no se especifica un límite de recursos en las consultas, se establece en 20 el número máximo de recursos devueltos.
- Con un parámetro opcional, se puede solicitar obtener en la respuesta el número total de recursos que existen en el sistema.

    `http://localhost:3000/api/v1/anuncios?precio=50-&includeTotal=true&token=eyJhbGciOiJIUzI1NiIsInRIsInR5cCI6I`

## Límites de acceso
En esta versión no se especifican límites de peticiones al API.

