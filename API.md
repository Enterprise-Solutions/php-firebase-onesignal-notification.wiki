### Registro de Usuario

### IP: 
192.168.1.124

### Method: 
POST

URL: apiNotification/AltaUsuario.php

### JSON Recibido:
```json
{"usuario":string,"nombre":string,"apellido":string,"one_signal":boolean o "firebase":boolean,"token_onesignal":string o "token_firebase":string}
```

### JSON Respuesta: 
Success
```json
{
    "resultado": "true",
    "id": 27
}
```
Error
```json
{
    "resultado": [
        "Usuario no válido",
        "Nombre no válido"
    ]
}
```
------------------

### Get Canales

### IP: 
192.168.1.126

### Method:
 GET

### URL: 
/firebase/ObtenerCanales.php

### JSON Respuesta: 

```json
[
    {
        "id": 1,
        "nombre": "Deportes"
    },
    {
        "id": 2,
        "nombre": "Música"
    },
    {
        "id": 3,
        "nombre": "Peliculas"
    },
    {
        "id": 4,
        "nombre": "Series"
    },
    {
        "id": 5,
        "nombre": "Anime"
    }
]
```
--------------------

### Registro de Canales

### IP: 
192.168.1.126

### Method: 
POST

URL: /firebase/CrearCanales.php

### JSON Recibido:
```json
{"nombre":string}
```

### JSON Respuesta: 
```json
{
    "resultado": "El Canal fue creado exitosamente!",
    "id": 36
}
```

--------------------

### Registro de ID Usuario y de Canales

### IP: 
192.168.1.126

### Method: 
POST

URL: /firebase/Usuario_x_Canales.php

### JSON Recibido:
```json
{"usuario_id":int , "canal_id":int}
```

### JSON Respuesta: 
```json
{
    "resultado": "OK"
}
```
