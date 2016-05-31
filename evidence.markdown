## Ewidencja

#### GET '/list/{listId}/client/{clientId}/evidences'
zwraca elementy z evidencji klienta:
```
{
    "status": "ok",
    "data": [
        {
            "id": 21,
            "name": "Test",
            "number": "",
            "createdAt": {
                "date": "2016-05-30 15:25:10",
                "timezone_type": 3,
                "timezone": "Europe/Berlin"
            },
            "details": [
                {
                    "id": 15,
                    "name": "Detail",
                    "number": "321",
                    "createdAt": {
                        "date": "2016-05-30 15:25:39",
                        "timezone_type": 3,
                        "timezone": "Europe/Berlin"
                    }
                }
            ]
        },
        {
            "id": 22,
            "name": "Test2",
            "number": "123",
            "createdAt": {
                "date": "2016-05-30 15:25:13",
                "timezone_type": 3,
                "timezone": "Europe/Berlin"
            },
            "details": []
        }
    ]
}
```

#### POST '/list/{listId}/client/{clientId}/evidences'
```
{
	"name": "name",
	"number": "number"
}
```
dodanie do ewidencji:
```
{
    "status": "ok",
    "data": {
        "id": 23,
        "name": "name",
        "number": "number",
        "createdAt": {
            "date": "2016-05-31 08:53:34",
            "timezone_type": 3,
            "timezone": "Europe/Berlin"
        },
        "details": []
    }
}
```
#### PUT '/list/{listId}/client/{clientId}/evidences/{evidenceId}'
```
{
	"name": "name2",
	"number": "number2"
}
```
edycja ewidencji:
```
{
    "status": "ok",
    "data": {
        "id": 23,
        "name": "name2",
        "number": "number2",
        "createdAt": {
            "date": "2016-05-31 08:53:34",
            "timezone_type": 3,
            "timezone": "Europe/Berlin"
        },
        "details": []
    }
}
```
#### DELETE '/list/{listId}/client/{clientId}/evidences/{evidenceId}'
usunięcie z ewidencji:
```
{
    "status": "ok"
}
```
#### POST '/list/{listId}/client/{clientId}/evidence/{evidenceId}/details'
```
{
	"name": "name",
	"number": "number"
}
```
dodanie szczegółu do ewidencji:
```
{
    "status": "ok",
    "data": {
        "id": 17,
        "name": "name",
        "number": "number",
        "createdAt": {
            "date": "2016-05-31 09:06:57",
            "timezone_type": 3,
            "timezone": "Europe/Berlin"
        }
    }
}
```
#### PUT '/list/{listId}/client/{clientId}/evidence/{evidenceId}/details/{detailId}'
```
{
	"name": "name 2",
	"number": "number 2"
}
```
edycja szczegółu:
```
{
    "status": "ok",
    "data": {
        "id": 17,
        "name": "name 2",
        "number": "number 2",
        "createdAt": {
            "date": "2016-05-31 09:06:57",
            "timezone_type": 3,
            "timezone": "Europe/Berlin"
        }
    }
}
```

#### DELETE '/list/{listId}/client/{clientId}/evidence/{evidenceId}/details/{detailId}'
usunięcie szczegółu:
```
{
    "status": "ok"
}
```