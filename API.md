### **Guia sobre los Endpoints**

***

## Agregar User
**Endpoint:** https://expokinal-backend2019.herokuapp.com/api/sign-up
**POST**

``` json
{
  "name": "nombre usuario",
  "username": "username",
  "email": "email",
  "password": "password",
  "image": "none"
}
```

## Agregar Team
**Endpoint:** https://expokinal-backend2019.herokuapp.com/api/create
**POST**

``` json
{
  "name": "name"
}
```
- El campo teamManager se obtiene del id del usuario logeado
- El array integrants no se envian datos porque los obtiene del token

## Agregar task
**Endpoint:** https://expokinal-backend2019.herokuapp.com/api/
**POST**

``` json
{
  "name": "nombre",
  "description": "descripcion",
  "deadline": "Es de tipo fecha",  
  "taskOwner": "[{ type: Schema.Types.ObjectId, ref: 'user' }]",
  "status": "String",
  "progress": "Number"
}
```

- El campo status se envía de forma automática desde el backend.
- El campo taskOwner Es de tipo user.

## Agregar Project
**Endpoint:** https://expokinal-backend2019.herokuapp.com/api/
**POST**

``` json
{
  "name": "String",
  "description": "String",
  "developerTeam": "{ type: Schema.Types.ObjectId, ref: 'team' }",
  "files": "[]"
}
```

- El campo projectOwner se obtiene del token del usuario logeado.
- El array files se inicializa como vació.

## Agregar Label
**Endpoint:** https://expokinal-backend2019.herokuapp.com/api/
**POST**

``` json
{
  "name": "name",
  "color": "color"
}
```

- El campo projectOwner se obtiene del token del usuario logeado.
- El array files se inicializa como vació.

## Obtener Promesas por Categorias (General)
**Endpoint:** https://dicc5xf090.execute-api.us-east-1.amazonaws.com/dev/obtener-promesas-por-categoria
**POST**

``` json
{
  "categoria": "Salud",
}
```

- Algún detalle lo comentamos

## Obtener Promesas por Candidato
**Endpoint:** https://gwea09by07.execute-api.us-east-1.amazonaws.com/dev/obtener-promesas-por-candidato
**POST**

``` json
{
  "candidato": "CandidatoX",
}
```

- Algún detalle lo comentamos

## Obtener Candidatos Por Partido
**Endpoint:** https://qleew39zyh.execute-api.us-east-1.amazonaws.com/dev/obtener-candidatos-por-partido
**POST**

``` json
{
  "partido": "Humanista",
}
```

- Algún detalle lo comentamos