## Примеры запросов для получения данных трекеров

### Неавторизованные запросы будут возвращать код 401

```
curl -v http://new.navi.cc/1.0/account

> GET /1.0/account HTTP/1.1
> User-Agent: curl/7.35.0
> Host: new.navi.cc
> Accept: */*
>

< HTTP/1.1 401 Unauthorized
< Server: nginx/1.4.1
< Date: Tue, 15 Mar 2016 08:54:38 GMT
< Content-Length: 0
< Connection: keep-alive
< Access-Control-Allow-Headers: content-type, if-modified-since, authorization, x-requested-with
< Access-Control-Allow-Methods: OPTIONS, GET, POST, PUT, PATCH, DELETE
< Access-Control-Allow-Credentials: true
< Access-Control-Allow-Origin: *
< www-authenticate: Bearer
<
```

### Авторизация в системе

* Имя пользователя: **fruttime_test**
* Пароль: **secret_password**

```bash
curl -i -H "Accept:application/json" -H "Content-Type:application/json; charset=UTF-8" -H "Origin: http://some-site.com" http://new.navi.cc/1.0/auth -d '{"grant_type":"password","username":"fruttime_test","password":"secret_password"}'

HTTP/1.1 200 OK
Server: nginx/1.4.1
Date: Tue, 15 Mar 2016 09:38:17 GMT
Content-Type: application/json; charset=utf-8
Content-Length: 175
Connection: keep-alive
Access-Control-Allow-Headers: content-type, if-modified-since, authorization, x-requested-with
Access-Control-Allow-Methods: OPTIONS, GET, POST, PUT, PATCH, DELETE
Access-Control-Allow-Credentials: true
Access-Control-Allow-Origin: http://some-site.com
vary: accept
set-cookie: access_token=arLyEuAQNHVq03chpxiZL9doJa5YRWUq; Version=1; Expires=Wed, 15-Mar-2017 09:38:17 GMT; Max-Age=31536000; Path=/
Expires: Tue, 15 Mar 2016 09:38:16 GMT
Cache-Control: no-cache
```

```json
{
    "token_type": "bearer",
    "scope": "",
    "resource_owner": "{user,fruttime_test}",
    "expires_in": "3600",
    "access_token": "arLyEuAQNHVq03chpxiZL9doJa5YRWUq"
}
```

Полученный токен **arLyEuAQNHVq03chpxiZL9doJa5YRWUq** используется для авторизованных запросов.

Для дальнейших запросов можно либо использовать установленный cookie, либо указывать заголовок:

> Authorization: Bearer arLyEuAQNHVq03chpxiZL9doJa5YRWUq

### Получить информацию по авторизованному пользователю (для получения списка систем):

```bash
curl -H "Authorization: Bearer arLyEuAQNHVq03chpxiZL9doJa5YRWUq" -H "Accept:application/json" http://new.navi.cc/1.0/account
```

```json
{
    "id": "ZnJ1dHRpbWVfdGVzdDpxjsLw8CNgAQ==",
    "username": "fruttime_test",
    "title": "fruttime_test",
    "email": "",
    "date": 1458033764,
    "skeys": [],
    "groups": []
}
```

В данном примере список ключей систем **skeys** пуст.

### Список систем для авторизованного пользователя можно получить выполнив запрос.

```bash
curl -H "Authorization: Bearer arLyEuAQNHVq03chpxiZL9doJa5YRWUq" -H "Accept:application/json" http://new.navi.cc/1.0/systems
```
```json
[]
```

Пока этот список тоже пуст.

### Добавление системы в список (выполняется однократно).

```bash
curl -i -H "Authorization: Bearer arLyEuAQNHVq03chpxiZL9doJa5YRWUq" -H "Content-Type:application/json; charset=UTF-8" -H "Accept:application/json" http://new.navi.cc/1.0/account/systems -d '{"cmd":"add","imeis":["863591027411499"]}'
```

```json
[
    {
        "result": "added",
        "system": {
            "dynamic": {
                "lastping": 1458035653,
                "csq": 26,
                "fsource": 7,
                "sats": 10,
                "dt": 1458035634,
                "latitude": 50.01132833333333,
                "longitude": 36.23800833333333,
                "speed": 0.0,
                "alt": 0,
                "course": 320,
                "vout": 13.0,
                "vin": 4.21,
                "fuel": 45,
                "adc1": 0,
                "res1": 0,
                "res2": 0,
                "res3": 0,
                "res4": 0,
                "res5": 0
            },
            "title": "ДземанИгорь",
            "tags": [],
            "swid": "3038",
            "public": true,
            "premium": 1434796318,
            "phone": "+",
            "params": {
                "notranslate": true,
                "fuel": [
                    {
                        "liters": 0,
                        "voltage": 0
                    },
                    {
                        "liters": 100,
                        "voltage": 10
                    }
                ],
                "fuelan": {
                    "middle": 10,
                    "stop": 1.2,
                    "corr": [
                        {
                            "speed": 5,
                            "value": 3.2
                        },
                        {
                            "speed": 30,
                            "value": 1.6
                        },
                        {
                            "speed": 60,
                            "value": 0.8206520433900073
                        },
                        {
                            "speed": 90,
                            "value": 0.8168262548641383
                        },
                        {
                            "speed": 120,
                            "value": 1.2880503058220325
                        },
                        {
                            "speed": 150,
                            "value": 2.3348725406051356
                        },
                        {
                            "speed": 180,
                            "value": 3.3642659052896104
                        }
                    ]
                }
            },
            "lock": false,
            "imei": "863591027411499",
            "icon": "caricon-attach",
            "hwid": "3073",
            "groups": [],
            "date": 1432117918,
            "car": {
                "hasFuelSensor": false,
                "note": "+380675753711",
                "insurance": "000000001",
                "number": "AX2148AC"
            },
            "balance": {
                "dt": 1458025193,
                "value": 4846.99
            },
            "id": "ODYzNTkxMDI3NDExNDk5"
        }
    }
]
```

Возвращается спискок объектов.

```json
{
    "result": "added",
    "system": {
        "id": "ODYzNTkxMDI3NDExNDk5",
        ...
    }
}
```

После этого запрос

```bash
curl -H "Authorization: Bearer arLyEuAQNHVq03chpxiZL9doJa5YRWUq" -H "Accept:application/json" http://new.navi.cc/1.0/account
```

```json
{
    "id": "ZnJ1dHRpbWVfdGVzdDpxjsLw8CNgAQ==",
    "username": "fruttime_test",
    "title": "fruttime_test",
    "email": "",
    "date": 1458033764,
    "skeys": [
        "ODYzNTkxMDI3NDExNDk5"
    ],
    "groups": [],
    "off": {}
}
```

будет возвращать список ключей доступных систем.

Аналогично запрос http://new.navi.cc/1.0/systems будет возвращать список объектов систем.

Данные трекеров хранятся в базе пакетами, размерностью 1 час.

### Получение списка пакетов:

```
curl -H "Authorization: Bearer arLyEuAQNHVq03chpxiZL9doJa5YRWUq" -H "Accept:application/json" http://new.navi.cc/1.0/geos/ODYzNTkxMDI3NDExNDk5/hours?from=0\&to=1000000
```

```json
{
    "system": "ODYzNTkxMDI3NDExNDk5",
    "from": 0,
    "to": 1000000,
    "hours": [
        405009,
        405008,
        405007,
        405006,
        ...
        403353,
        403354,
        405010
    ]
}
```

Поле **hours** содержит список значений часа, в котором есть данные от трекера. Значение является unixtime значением, разделенным на 3600.
Например значение 405009 означает что в диапазоне:

> Tue Mar 15 2016 11:00:00 GMT+0200 (EET) ... Tue Mar 15 2016 11:59:59 GMT+0200 (EET)

есть данные от трекера.

### Получение данных трекера

Для получения данных за нужный период, нужно указать диапазон "часовых" пакетов:

Например, для получения данных за 15 марта 2016 г:

```
curl -H "Authorization: Bearer arLyEuAQNHVq03chpxiZL9doJa5YRWUq" -H "Accept:application/json" http://new.navi.cc/1.0/geos/ODYzNTkxMDI3NDExNDk5?from=404878\&to=405021
```

**Важно !!!**

Основной сервис использует получение Гео-данных в бинарном формате (Accept:application/octet-stream).

```
curl -H "Authorization: Bearer arLyEuAQNHVq03chpxiZL9doJa5YRWUq" -H "Accept:application/octet-stream" http://new.navi.cc/1.0/geos/ODYzNTkxMDI3NDExNDk5?from=404878\&to=405021 > data.binary
```

Ответ в формате JSON нужно использовать только для получения небольших порций данных (обычно 1 час).
Для получения данных за сутки и более, нужно использовать бинарный формат.
В дальнейшем, возможно, будет введено ограничение в API на получение больших порций данных в формате JSON.

Описание формата бинарных данных можно найти [тут](http://doc.api.navi.cc/v3/geo/get/).
