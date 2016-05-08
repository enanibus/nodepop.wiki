[Home](https://github.com/enanibus/nodepop/wiki)

###lista de tags

####Objetivo
- Devuelve una lista con todos los tags (categorías) que pueden identificar a un producto anunciado. 

#### URL 
/api/v1/tags

#### Método
GET

####Parámetros

####Ejemplo
```
http://localhost:3000/api/v1/tags
```

```javascript
{
  "success": true,
  "rows": [
    "work",
    "lifestyle",
    "motor",
    "mobile"
  ]
}
```

####Observaciones