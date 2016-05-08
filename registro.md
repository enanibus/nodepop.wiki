[Home](https://github.com/enanibus/nodepop/wiki)

###registro

####Objetivo
- Crear un nuevo usuario en el sistema para poder utilizar los servicios del API

#### URL 
/api/v1/usuarios/registro

#### Método
POST

####Parámetros
- **nombre** : Nombre de usuario (requerido)
- **email**: Correo electrónico del usuario (requerido)
- **clave**: Clave del usuario (requerido)
####Ejemplo

`http://localhost:3000/api/v1/usuarios/registro?lang=es`

```
{
  "success": true,
  "message": "{ audit: Sun May 08 2016 23:20:54 GMT+0200 (CEST),\n  _id: 572fadb6dd8cf4b8839a21f2,\n  clave: '2c21c2ca47ea442c3a2dcfa5ebfc4a2335cbb239bd4def83c9b7e0f95627874b',\n  email: 'jacobo12@gmail.com',\n  nombre: 'jacobo',\n  __v: 0 } => User inserted successfully!"
}
```

####Observaciones