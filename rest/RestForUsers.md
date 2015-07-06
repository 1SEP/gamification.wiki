# API для работы с сущностью user
## Получить сведения о пользователе по его id
```
#!html
Get: /user/1.json?authToken=1234n45n
```


### Ответ сервера
#### Статусы
* **200** - Запрос прошел удачно
* **401** - Не авторизирован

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
