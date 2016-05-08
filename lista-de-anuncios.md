[Home](https://github.com/enanibus/nodepop/wiki)

###lista de anuncios

####Objetivo
- Lista de anuncios paginada

#### URL 
/api/v1/anuncios

#### Método
GET

####Parámetros

- **token**: obligatorio
- **start**: opcional, por defecto 0
- **limit**: opcional, por defecto null; si no se espcifica, el API devuelve 20 ítems en cada llamada
- **sort**: `sort=precio`, por ejemplo, devuelve la lista ordenada por precio
- **venta**: true/false, opcional
- **precio**: opcional,
    - `precio=10-50`: Anuncios con el precio >= 10 y <= 50
    - `precio=10-`: Anuncios con el precio >= 10
    - `precio=10`: Anuncios con el precio = 10
    - `precio=-50`: Anuncios con el precio <= 50
- **nombre**: filtro de productos por nombre , opcional. El texto coincidirá con el inicio del nombre de producto.
- **tag**: opcional,  `tag=mobile` devuelve todos los anuncios que contengan dicha etiqueta
- **includeTotal**: opcional, proporciona todos los registros de la colección que cumplan el criterio de entrada. Si no se especifica limite, devolvería en salida un atributo adicional `total` con el número de registros totales.

####Ejemplo
```
http://localhost:3000/api/v1/anuncios?precio=50-&includeTotal=true&token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6IjU3MmNmZTg2Zjc0ZmExMDMyZWYxZTNlMyIsImlhdCI6MTQ2MjU2OTQwMiwiZXhwIjoxNDYyNzQyMjAyfQ.97Dwm8BOVWBg_Rm-CYOvG2D_yKI0N1LFABSe0kCO5vM
```

```javascript
{
  "success": true,
  "total": 5,
  "rows": [
    {
      "_id": "572cfe86f74fa1032ef1e3d7",
      "nombre": "Bicicleta Scott",
      "venta": true,
      "precio": 230.15,
      "foto": "bici.jpg",
      "__v": 0,
      "audit": "2016-05-06T20:28:54.749Z",
      "tags": [
        "lifestyle",
        "motor"
      ]
    },
    {
      "_id": "572cfe86f74fa1032ef1e3db",
      "nombre": "Drone GoPro",
      "venta": true,
      "precio": 299,
      "foto": "dron.jpg",
      "__v": 0,
      "audit": "2016-05-06T20:28:54.764Z",
      "tags": [
        "lifestyle",
        "motor"
      ]
    },
    {
      "_id": "572cfe86f74fa1032ef1e3da",
      "nombre": "Samsung Galaxy 6",
      "venta": false,
      "precio": 190,
      "foto": "samsung.jpg",
      "__v": 0,
      "audit": "2016-05-06T20:28:54.763Z",
      "tags": [
        "mobile",
        "work"
      ]
    },
    {
      "_id": "572cfe86f74fa1032ef1e3e0",
      "nombre": "iMac 27'' 2011",
      "venta": false,
      "precio": 199.99,
      "foto": "imac.jpg",
      "__v": 0,
      "audit": "2016-05-06T20:28:54.774Z",
      "tags": [
        "lifestyle",
        "mobile",
        "work"
      ]
    },
    {
      "_id": "572cfe86f74fa1032ef1e3e1",
      "nombre": "Puch Cobra Classic",
      "venta": true,
      "precio": 499,
      "foto": "moto.jpg",
      "__v": 0,
      "audit": "2016-05-06T20:28:54.775Z",
      "tags": [
        "work",
        "motor"
      ]
    }
  ]
}

```


####Observaciones