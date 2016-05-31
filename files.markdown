## Pliki klienta

#### GET '/list/{listId}/client/{clientId}/files'
lista plików klienta:
```
{
    "status": "ok",
    "data": [
        {
            "id": 124,
            "fileName": "test (2).pdf",
            "size": 418012,
            "createdAt": {
                "date": "2016-05-31 09:29:17",
                "timezone_type": 3,
                "timezone": "Europe/Berlin"
            }
        }
    ]
}
```
#### GET '/list/{listId}/client/{clientId}/files/{fileId}'
pobranie pliku, zwraca plik

#### POST '/list/{listId}/client/{clientId}/files'
parametr POST 'file' z plikiem, zwraca:
```
{
    "status": "ok",
    "data": {
        "id": 125,
        "fileName": "test (2).pdf",
        "size": 418012,
        "createdAt": {
            "date": "2016-05-31 09:31:58",
            "timezone_type": 3,
            "timezone": "Europe/Berlin"
        }
    }
}
```
#### DELETE '/list/{listId}/client/{clientId}/files/{fileId}'
usunięcie pliku:
```
{
    "status": "ok"
}
```