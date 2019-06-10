### **Guia sobre los Endpoints**

***

## Agregar User
**Endpoint:** https://expokinal-backend2019.herokuapp.com/api/v1/users/sign-up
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
**Endpoint:** https://expokinal-backend2019.herokuapp.com/api/v1/teams/create
**POST**

``` json
{
  "name": "name"
}
```
- El campo teamManager se obtiene del id del usuario logeado
- El array integrants no se envian datos porque los obtiene del token

## Agregar task
**Endpoint:** https://expokinal-backend2019.herokuapp.com/api/v1/tasks/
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
**Endpoint:** https://expokinal-backend2019.herokuapp.com/api/v1/projects/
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
**Endpoint:** https://expokinal-backend2019.herokuapp.com/api/v1/labels/
**POST**

``` json
{
  "name": "name",
  "color": "color"
}
```


## Obtener Task
**Endpoint:** https://expokinal-backend2019.herokuapp.com/api/v1/tasks/
**GET**
``` json
{
  
}
```

## Obtener Project
**Endpoint:** https://expokinal-backend2019.herokuapp.com/api/v1/projects/
**GET**

``` json
{
  
}
```

## Editar User
**Endpoint:** https://expokinal-backend2019.herokuapp.com/api/v1/users/
**PUT**

``` json
{
  "name": "nombre usuario",
  "username": "username",
  "email": "email",
  "image": "none"  
}
```

## Editar Team
**Endpoint:** https://expokinal-backend2019.herokuapp.com/api/v1/teams/
**PUT**

``` json
{
   "name": "name"
}
```

## Editar Task
**Endpoint:** https://expokinal-backend2019.herokuapp.com/api/v1/tasks/
**PUT**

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
## Editar Project
**Endpoint:** https://expokinal-backend2019.herokuapp.com/api/v1/projects/
**PUT**

``` json
{
   "name": "String",
   "description": "String",
   "developerTeam": "{ type: Schema.Types.ObjectId, ref: 'team' }",
   "files": "[]"
}
```

## Editar Label
**Endpoint:** https://expokinal-backend2019.herokuapp.com/api/v1/labels/
**PUT**

``` json
{
   "name": "name",
   "color": "color"
}
```

## Eliminar User
**Endpoint:** https://expokinal-backend2019.herokuapp.com/api/v1/users/
**DELETE**

``` json
{
   
}
```

## Eliminar Team
**Endpoint:** https://expokinal-backend2019.herokuapp.com/api/v1/teams/
**DELETE**

``` json
{
   
}
```

## Eliminar Integrante Team
**Endpoint:** https://expokinal-backend2019.herokuapp.com/api/v1/teams/
**DELETE**

``` json
{
   
}
```

## Eliminar Task
**Endpoint:** https://expokinal-backend2019.herokuapp.com/api/v1/tasks/
**DELETE**

``` json
{
   
}
```

## Eliminar Project
**Endpoint:** https://expokinal-backend2019.herokuapp.com/api/v1/projects/
**DELETE**

``` json
{
   
}
```

## Eliminar Label
**Endpoint:** https://expokinal-backend2019.herokuapp.com/api/v1/labels/
**DELETE**

``` json
{
   
}
```