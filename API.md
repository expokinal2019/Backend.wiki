### **Guia sobre los Endpoints**

***

## Registrarse
**Endpoint:** https://expokinal-backend2019.herokuapp.com/api/v1/users/sign-up
**POST**

``` json
{
  "email": "email",
  "password": "password",
  "name": "name",
  "username": "username"
}
```

## Iniciar Sesion
**Endpoint:** https://expokinal-backend2019.herokuapp.com/api/v1/users/login
**POST**

``` json
{
  "email": "email",
  "password": "password",
}
```

* Se devuelve el token que deberá de ser usado en todos los métodos que requiera autorización.

## Borrar cuenta
**Endpoint:** https://expokinal-backend2019.herokuapp.com/api/v1/users/:id
**DELETE** **Requiere Autorizacion**

* Solo el dueño de la cuenta puede borrar su cuenta.


## Editar datos del usuario Logeado
**Endpoint:** https://expokinal-backend2019.herokuapp.com/api/v1/users/:id
**POST** **Requiere Autorizacion**

``` json
{
  "email": "email",
  "password": "password", // Aun no disponible
  "name": "name",
  "username": "username",
  "email": "email"
}
```

## Subir Imagen
**Endpoint:** https://expokinal-backend2019.herokuapp.com/api/v1/users/:id/subir-imagen
**POST** **Requiere Autorización**

## Obtener una imagen
**Endpoint:** https://expokinal-backend2019.herokuapp.com/api/v1/users/imagen/:nombreImagen
**GET**

## Crear etiqueta
**Endpoint:** https://expokinal-backend2019.herokuapp.com/api/v1/labels/
**POST** **Requiere Autorizacion**

``` json
{
  "name": "name",
  "color": "color" // El color se debe de mandar en Hexadecimal
}
```

* Por ahora no se pide autorización pero manden en los headers el token porque sera agregado para evitarles tener que añadirlo luego

## Obtener todas las etiqueta
**Endpoint:** https://expokinal-backend2019.herokuapp.com/api/v1/labels/
**Get** **Requiere Autorizacion**

* Este endpoint luego cambiara, las etiquetas solo se podran obtener y crear a nivel de proyecto.

## Editar etiqueta
**Endpoint:** https://expokinal-backend2019.herokuapp.com/api/v1/labels/:id
**PUT** **Requiere Autorizacion**

``` json
{
  "name": "name",
  "color": "color" // El color se debe de mandar en Hexadecimal
}
```

## Eliminar etiqueta
**Endpoint:** https://expokinal-backend2019.herokuapp.com/api/v1/labels/:id
**DELETE** **Requiere Autorizacion**

## Crear equipo
**Endpoint:** https://expokinal-backend2019.herokuapp.com/api/v1/teams/
**POST** **Requiere Autorización**

``` json
{
  "name": "name"
}
```

* El dueño del equipo se obtiene automáticamente del token.

## Agrega miembro al equipo
**Endpoint:** https://expokinal-backend2019.herokuapp.com/api/v1/teams/:teamID/addIntegrant/:userId
**PUT** **Requiere autorización**

* Este endpoint luego cambiara, las etiquetas solo se podrán obtener y crear a nivel de proyecto.

## Eliminar equipo
**Endpoint:** https://expokinal-backend2019.herokuapp.com/api/v1/teams/:teamId
**DELETE** **Requiere Autorización**

## Eliminar miembro del equipo
**Endpoint:** https://expokinal-backend2019.herokuapp.com/api/v1/teams/:teamId/removeIntegrant/:integrantId
**DELETE**