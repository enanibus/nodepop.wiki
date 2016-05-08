[Home](https://github.com/enanibus/nodepop/wiki)

###guardar pushtoken

####Objetivo
- Guarda token de push, para poder enviar notificaciones a todos los usuarios de la app (anónimos o registrados), o a un usuario registrado concreto usando su ID.

#### URL 
/api/v1/pushtokens

#### Método
POST

####Parámetros
- **plataforma** : obligatorio
- **email**: obligatorio
- **token**: obligatorio

####Ejemplo

```javascript
http://localhost:3000/api/v1/pushtokens?plataforma=ios&token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6IjU3MmI4YmQyMTU2OWQ5NTEwZjJlNzRiYyIsImlhdCI6MTQ2MjQ4NTExNSwiZXhwIjoxNDYyNjU3OTE1fQ.iufiJOS_s0QSbCOdRQN8q57PZ5OPn1rJdGUKti5meSc&email=jacobo@gmail.com
```

```javascript
{
  "success": true,
  "message": "{ audit: Sun May 08 2016 21:51:24 GMT+0200 (CEST),\n  _id: 572f98bcdd8cf4b8839a21f0,\n  email: 'jacobo@gmail.com',\n  token: 'eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6IjU3MmI4YmQyMTU2OWQ5NTEwZjJlNzRiYyIsImlhdCI6MTQ2MjQ4NTExNSwiZXhwIjoxNDYyNjU3OTE1fQ.iufiJOS_s0QSbCOdRQN8q57PZ5OPn1rJdGUKti5meSc',\n  plataforma: 'ios',\n  __v: 0 } => Token pushed successfully!"
}
```

####Observaciones