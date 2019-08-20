### Registro de Usuario
### IP: 
192.168.1.124
### Method: 
### POST
URL: apiNotification/AltaUsuario.php

### JSON Recibido:
```json
{"usuario":"Maria12345","nombre":"Esteban","apellido":"Cartes","one_signal":"true","firebase":"true","token_onesignal":"vdanfvbajvavbfahjvbv","token_firebase":"fjdfbvhbvfdhjvhfv"}
```

### JSON Respuesta: 
```json
{
    "resultado": "true",
    "id": 27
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
