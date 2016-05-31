## Sprzedaż

#### GET '/list/{listId}/client/{clientId}/sales'
lista sprzedaży klienta:
```
{
    "status": "ok",
    "data": [
        {
            "id": 89,
            "name": "Test 1",
            "price": "100.00",
            "type": 1,
            "items": [
                {
                    "id": 1,
                    "text": "Test 1 1",
                    "doneAt": null,
                    "doneByUser": null,
                    "file": null
                }
            ]
        }
    ]
}
```

#### POST '/list/{listId}/client/{clientId}/sales'
```
{
    "name": "Name",
    "price": 100.29,
    "type": 2
}
```
dodanie sprzedaży:
```
{
    "status": "ok",
    "data": {
        "id": 90,
        "name": "Name",
        "price": 100.29,
        "type": 2,
        "items": []
    }
}
```

#### PUT '/list/{listId}/client/{clientId}/sales/{saleId}'
```
{
    "name": "Name 2",
    "price": 100,
    "type": 3
}
```
edycja sprzedaży:
```
{
    "status": "ok",
    "data": {
        "id": 90,
        "name": "Name 2",
        "price": 100,
        "type": 3,
        "items": []
    }
}
```

#### DELETE '/list/{listId}/client/{clientId}/sales/{saleId}'
usunięcie sprzedaży:
```
{
    "status": "ok"
}
```

#### POST '/list/{listId}/client/{clientId}/sale/{saleId}/details'
```
{
    "text": "Test 123"
}
lub
plik w parametrze POST 'file'
```
dodanie szczegółu sprzedaży:
```
{
    "status": "ok",
    "data": {
        "id": 1,
        "text": "Test 123",
        "doneAt": null,
        "doneByUser": null,
        "file": null
    }
}

lub

{
    "status": "ok",
    "data": {
        "id": 1,
        "text": null,
        "doneAt": null,
        "doneByUser": null,
        "file": {
            "id": 126,
            "fileName": "test (2).pdf",
            "size": 418012,
            "createdAt": {
                "date": "2016-05-31 09:47:28",
                "timezone_type": 3,
                "timezone": "Europe/Berlin"
            }
        }
    }
}
```

#### DELETE '/list/{listId}/client/{clientId}/sale/{saleId}/details/{detailId}'
usuwanie szczegółu:
```
{
    "status": "ok"
}
```

#### PUT '/list/{listId}/client/{clientId}/sale/{saleId}/details/{detailId}/toggleCheck'
oznaczenie lub odznaczenie szczegółu:
```
{
    "status": "ok",
    "data": {
        "id": 204,
        "text": "Test 123",
        "doneAt": {
            "date": "2016-05-31 09:51:19",
            "timezone_type": 3,
            "timezone": "Europe/Berlin"
        },
        "doneByUser": {
            "id": 1,
            "name": "Administrator",
            "avatar": ""
        },
        "file": null
    }
}
```