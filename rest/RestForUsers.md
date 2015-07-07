# API для работы с сущностью user
## Получить сведений о пользователе по его id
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

## Удаление пользователя по id
```
#!html
DELETE:
api/v1/user/1.json?authToken=1T2O3K4E5N
```


### Ответ сервера
#### Статусы

* **200** - Запись удалена
* **401** - Попытка удаления без авторизации
* **400** - Пользователя не существует
* **403** - Не хватает привилегий на это

#### Пример ответа без ошибки

```
#!json
{
    "meta": {
        "code": "200",
        "status": "success"
    },
    "data": {
        "id": "1",
        "email": "mail@example.com"
    }
}
```
После удаления сервер возвращает id удаленного пользователя и его email.


#### Пример ответа с ошибкой

```
#!json
{
    "meta": {
        "code": "401",
        "status": "error",
        "message": "You are not logged in"
    },
    "data": "AuthorizationException"
}
```

Поле "code" может принимать три значения: "401" и "400", "403".

Поле "message" может принимать следующие варианты значений:

* **You are not logged in** - попытка изменения без авторизации
* **User with <id> is not found** - пользователь с запрашиваемым id не может быть найден
* **You do not have permissions** - не хватает привилегий

Поле "data" может принимать следующие варианты значений:

* **AuthorizationException** - ошибка доступа
* **UserNotFoundException** - пользователь не найден
* **PermissionsException** - не хватает привилегий

=======


========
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
<<<<<<< HEAD
=======

>>>>>>> 4dd34fb8fa19c27ce20780f426e6c8a9fdbf0d16
>>>>>>> aeea40da8a1ee9045441fe14833403eb13a86b9e
