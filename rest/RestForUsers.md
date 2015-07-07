# API для работы с сущностью user
## Получить сведения о пользователе по его id
```
#!html
Get: api/v1/user/1.json?authToken=1234n45n
```


### Ответ сервера
#### Статусы
* **200** - Запрос прошел удачно
* **401** - Не авторизирован
* **403** - Нет прав доступа

####Пример ответа без ошибок
```json
{  
    "meta":{
      "code": "200",
      "status": "success",
    },
    "data":{

        "authData": {
            "email": "named@example.com",
            "passwordHash": "aasdwqeqwea",
          },
          "PersonInfo": {
            "firstName": "Big",
            "lastName": "Russian",
            "patronymic": "Boss",
            "birthday": "10.02.1987",
            "posts": {
              "id": 6,
              "name": "Big Russian Boss",
              "description": "very good job",
            },
            "role":"user",
            "photo":"URL path"
          },
    }
}
```


#### Пример ответа с ошибкой
```json
{
  "meta":{
    "code": 401,
    "status":"error",
    "message": "description error",
  }
}
```




## Обновление данных пользователя
```
#!html
POST: api/v1/user/1.json?authToken=1234n45n
```


###Пример тела запроса
```json
{
      "authData": {
          "email": "named@example.com",
        },
        "PersonInfo": {
          "firstName": "Big",
          "lastName": "Russian",
          "patronymic": "Boss",
          "birthday": "10.02.1987",
          "posts": {
            "id": 6,
            "name": "Big Russian Boss",
            "description": "very good job",
          },
          "role":"user",
          "photo":"URL path"
        },
  }
}
```


### Ответ сервера
#### Статусы
* **200** - Запрос прошел удачно
* **401** - Не авторизирован
* **403** - Нет прав доступа

####Пример ответа без ошибок
```json
{  
    "meta":{
      "code": "200",
      "status": "success",
    },
}
```

#### Пример ответа с ошибкой
```json
{
  "meta":{
    "code": 403,
    "status":"error",
    "message": "description error",
  },
  "authData": {
      "email": "named@example.com",
    },
    "PersonInfo": {
      "firstName": "Big",
      "lastName": "Russian",
      "patronymic": "Boss",
      "birthday": "10.02.1987",
      "posts": {
        "id": 6,
        "name": "Big Russian Boss",
        "description": "very good job",
      },
      "role":"user",
      "photo":"URL path"
    },
  }
}
```
