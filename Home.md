# Documentación de Toma-y-Daca

_Integrantes:_
* López Cañás, Federico | 144.398-7 
* Palumbo, Nahuel | 144.152-8 
* Raffellini, Carlos Esteban | 128.577-4 
* Sorella, Javier Victor | 120.236-4 

## Facebook App
 - Se accede mediante el siguiente link: https://apps.facebook.com/tacs_grupo_tres/
 - Recomendamos correr la App en Chrome (algunos JS no corren bien en Firefox)

## Deploy en Entorno local
 - Ver [Readme.md](https://github.com/charlyraffellini/toma-y-daca/blob/staging/README.md)
 - En entornos de 32-bits, cambiar el siguiente parámetro de la configuración del Pom:
``
 <jvmFlag>-Xmx512m</jvmFlag>
``
 - En entornos de 64-bits, cambiar el siguiente parámetro de la configuración del Pom:
``
<jvmFlag>-Xmx1024m</jvmFlag>
``

## Requests to API
 - Todos los requests a endpoints serán accesibles una vez abierta la sesión con /facelogin.
 - Todos los recursos pegan contra https://staging-toma-y-daca.appspot.com/
 - Para hacer POST mediande Postman, utilizar siempre el formato x-www-form-urlencoded.

--

#### Login con Facebook
_**GET** /facelogin_ >> Esto redirige hacia >>> _**GET** /face_
- Respuesta:
```
{
 "id":00000000000000000, 
 "name":"XXXXXXX XXXXXXX",
 "accessToken":"CAAMVcjM3wl8EstoEsUnAccessTokenTruchoNl2OCggI2g7HUw8ZAKmw8ZBnZBtcpa8ZCibtyz8DIro6ZAzwxWPEaK6OwGyeRA9TebZA5fKLDQRAAPS70dVPf7dEXZClmPWCfi9f0XDAmTs2TXOphoriX5OYFsMOBZC5GZBp4nZA0zmy8FfZCCZA2lVKf1HtHkH9dhjUKlTDZBDf6UIcvppkuLO1"
}
```

--- 

#### Usuario
_**GET** /me_ 
- Respuesta:
```
{
 "id":00000000000000000, 
 "fullname":"XXXXXXX XXXXXXX"
}
```
--
_**GET** /users_ 
- Respuesta:
```
[
 {
  "id":00000000000000000, 
  "fullname":"XXXXXXX XXXXXXX"
 },
 {...}
]
```

--- 

#### Amigos
_**GET** /friends_ 
- Respuesta:
```
[
 {
  "id":00000000000000000, 
  "fullname":"XXXXXXX XXXXXXX"
 },
 {...}
]
```
--
_**POST** /friends_ 
- Body:
```
{
 "friendId":00000000000000000
}
```
- Devuelve 500 si friendId no se encuentra en DB.

--- 
#### Items
_**GET** /items_ 
- Respuesta:
```
[
 {
  "id":00000000000000000, 
  "owner":
  {
   "id":00000000000000000, 
   "fullname":"XXXXXXX XXXXXXX"
  },
  "description":"Una descripción",
  "picture": "Una foto"
 },
 {...}
]
```
--
_**GET** /friends/{friendId}/items_ 
- Respuesta:
```
[
 {
  "id":00000000000000000, 
  "owner":
  {
   "id":00000000000000000, 
   "fullname":"XXXXXXX XXXXXXX"
  },
  "description":"Una descripción",
  "picture": "Una foto"
 },
 {...}
]
```
--
_**POST** /items_ 
- Body:
```
{
 "meliId":"MLA000000000",
 "wallPost":("True"|"False")
}
```
- Response: _itemId_
- Devuelve 500 si la api de Meli no encuentra meliId

--
_**DELETE** /items/{itemId}_ 

--- 

#### Intercambios
_**GET** /trades_ 
- Respuesta:
```
[
 {
  "senderItem":
  {
   "id":00000000000000000, 
   "owner":
   {
    "id":00000000000000000, 
    "fullname":"XXXXXXX XXXXXXX"
   },
   "description":"Una descripción",
   "picture": "Una foto"
  },
  "receiverItem":
  {
   "id":00000000000000000, 
   "owner":
   {
    "id":00000000000000000, 
    "fullname":"XXXXXXX XXXXXXX"
   },
   "description":"Una descripción",
   "picture": "Una foto"
  }
 },
 {...}
]
```
--
_**POST** /trades_ 
- Body:
```
{
 "friendId":00000000000000000,
 "friendItemId":00000000000000000,
 "userItemId":00000000000000000
}
```
- Response: _tradeId_
- Devuelve 500 si:
  - friendId, friendItemId o userItemId no se encuentran en DB
  - alguno de los items no pertenecen a sus usuarios
  - el usuario no es amigo de friendId

--
_**PUT** /trades/{tradeId}_ 
- Body:
```
{
 "response":("accepted"|"rejected"),
 "wallPost":("True"|"False")
}
```
- Devuelve 500 si:
  - El {tradeId} no pertenece al usuario logueado
  - El {tradeId} no existe

----

## Interfaz Gráfica
  - **Toma-y-Daca**: Mensaje de Bienvenida
  - **Buscar Items**: Buscar items en Mercado Libre a partir de un input. Se elije un item, el cual puede guardarse en "Mis Items", con la opción de publicar dicha acción en el muro de FB.
  - **Usuarios**: Se listan todos los usuarios del sistema, con la opción de poder agregar como amigos aquellos que no lo son.
  - **Mis Items**: Se listan los items guardados en "Buscar Items", con la opción de eliminarlos de la lista.
  - **Mis Amigos**: Se listan los amigos guardados en "Usuarios".
  - **Items de Amigos**: Se listan todos los items de mis amigos, con la opción de solicitar un trueque de alguno de ellos. Se cargará una nueva vista dando la opción de elegir uno de mis items a cambio y así enviar una solicitud.
  - **Solicitudes**: Se listan las solicitudes que me fueron enviadas por otros usuarios, con la opción de Aceptar o Rechazar la solicitud y enviar un post al muro de la contraparte.

----

## Tecnologías Utilizadas
 - NinjaFramework
 - Jetty
 - Jersey
 - Surefire
 - Travis CI / Github
 - Maven
 - Meli Api
 - Facebook Api
 - Angular JS / jQuery
 - CoffeeScript JS
 - TinyMCE
 - CSS / Bootstrap
 - Google App Engine
 - Objectify