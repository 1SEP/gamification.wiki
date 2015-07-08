# API для работы с сущностью user
## Получить сведения о пользователе по его id
```
#!html
GET: user/1
auth_token:1234n45n
```


### Ответ сервера
#### Статусы
* **200** - Запрос прошел удачно
* **401** - Не авторизован
* **403** - Нет прав доступа

####Пример ответа без ошибок в формате json
```json
{  
    "meta":{
      "code": "200",
      "status": "success",
    },
    "data":{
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


#### Пример ответа с ошибкой в формате json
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
DELETE: user/1
auth_token:1T2O3K4E5N
```


### Ответ сервера
#### Статусы

* **200** - Запись удалена
* **401** - Попытка удаления без авторизации
* **400** - Пользователя не существует
* **403** - Не хватает привилегий на это

#### Пример ответа без ошибки в формате json

```json
{
    "meta": {
        "code": "200",
        "status": "success"
    }
}
```

#### Пример ответа с ошибкой в формате json

```json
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



## Обновление данных пользователя
```
#!html
PUT: user/1
authToken: 1234n45n
```


###Пример тела запроса в формате json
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

####Пример ответа без ошибок в формате json
```json
{  
    "meta":{
      "code": "200",
      "status": "success",
    },
}
```

#### Пример ответа с ошибкой в формате json
```json
{
  "meta":{
    "code": 403,
    "status":"error",
    "message": "description error",
  },
  "data": {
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
}
```
