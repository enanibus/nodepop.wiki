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

`http://localhost:3000/api/v1/usuarios/authenticate`

```javascript
{
  "success": true,
  "response": {
    token: "eyJhbGciOiJI......4zRb6w3-hI7aM"
  }
}
```
####Observaciones