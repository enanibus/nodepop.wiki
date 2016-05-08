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
  "message": {
    token: "token: 'eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6IjU3MmI4YmQyMTU2OWQ5NTEwZjJlNzRiYyIsImlhdCI6MTQ2MjQ4NTExNSwiZXhwIjoxNDYyNjU3OTE1fQ.iufiJOS_s0QSbCOdRQN8q57PZ5OPn1rJdGUKti5meSc'"
  }
}
```
####Observaciones