[Home](https://github.com/enanibus/nodepop/wiki)

###autenticación

####Objetivo
- Hacer login en el sistema para obtener un token para poder utilizar el API

#### URL 
/api/v1/usuarios/authenticate

#### Método
POST

####Parámetros
- **email**: obligatorio
- **clave**: obligatorio

####Ejemplo

```
http://localhost:3000/api/v1/usuarios/authenticate
```

```javascript
{
  "success": true,
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6IjU3MmZiOWNjOTg2ODRiOGM5MGViNzA3OSIsImlhdCI6MTQ2Mjc0NjI2MiwiZXhwIjoxNDYyOTE5MDYyfQ.C0CgDWMWqCq2zfENwCUKGrBUC9KjLHflIVyiScYKjfk"
}
```

####Observaciones