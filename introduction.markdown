## Wstęp

### Założenia
API dostępne pod https://cloud.damnlist.com/mobile/v1 spełnia następujące założenia:
+ API zawsze zwraca dokument JSON
+ content_type = application/json
+ autoryzacja odbywa się po sygnatruze HMAC
+ zapytania GET i DELETE mogą mieć parametry URL
+ każda prawidłowa odpowiedź zawiera ``{"status": "ok"}``

### Standardowe odpowiedzi
#### Potwierdzenie
```
{
    "status": "ok"
}
```
+ zawsze HTTP STATUS równy 200
+ pole status = "ok"

#### Błąd
```
{
    "status": "error",
    "error": "AccessDenied"
}
```
+ błąd ma zawsze HTTP STATUS inny niż 200 (400,401,403,404,500)
+ jego pole status = "error"
+ pole error może zawierać dodatkową podpowiedź

### Autoryzacja
Autoryzacja odbywa się za pomocą sygnatury HMAC wyliczonej na podstawie ``public``, zapytania i hashowania za pomocą klucza ``private``.

klucz ``public`` przesyłany jest w nagłówku ``X-public``, wyliczony podpis w ``X-hmac``.

Parę kluczy ``PUBLIC`` i ``PRIVATE`` otrzymujemy poprzez zapytanie:  
```
POST /login  
z parametrami POST:  
login: zawierający login do Damnlist  
password: hasło  
```
odpowiedz:
```
{
    "status": "ok",
    "user": {
        "public": "twój klucz publiczny",
        "private": "twój klucz prywatny",
        "date": {
            "date": "2016-05-30 13:29:12",
            "timezone_type": 3,
            "timezone": "Europe/Berlin"
        }
    }
}
```
#### Wyliczanie sumy HMAC dla żądań GET i DELETE
```
X-hmac = hash_hmac('SHA1' ,PUBLIC+REQUEST_PATH+HTTP_PARAMS, PRIVATE)
```
np.
```
GET https://cloud.damnlist.com/mobile/v1/list/1/clients?q=test
PUBLIC = '12345asd'
PRIVATE = 'querty123'
X-hmac = hash_hmac('SHA1', '12345asd'+'/mobile/v1/list/1/clients?q=test', 'querty123')
```
#### Wyliczanie sumy HMAC dla żądań POST i PUT
```
X-hmac = hash_hmac('SHA1', PUBLIC+REQUEST_PATH+HTTP_POST_JSON_BODY, PRIVATE)
```
np.
```
POST https://cloud.damnlist.com/mobile/v1/list/1/client/10/sale/77/details  
{"text": "test"}
PUBLIC = '12345asd'
PRIVATE = 'querty123'
X-hmac = hash_hmac('SHA1', '12345asd'+'/mobile/v1/list/1/client/10/sale/77/details'+{"text": "test"}, 'querty123')
```