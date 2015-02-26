# Documentación de Toma-y-Daca

_Integrantes:_
* López Cañás, Federico | 144.398-7 
* Palumbo, Nahuel | 144.152-8 
* Raffellini, Carlos Esteban | 128.577-4 
* Sorella, Javier | 120.236-4 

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

## Facebook App
 - https://apps.facebook.com/tacs_grupo_tres/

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