# API для работы с сущностью user
## Получить сведения о пользователе
```
#!html
GET: user/1.json
auth_token: 1T2O3K4E5N
```

### Ответ сервера в формате json

В ответе передаються все поля сущностей [User](https://github.com/1SEP/gamification/wiki/Models#%D0%A1%D1%83%D1%89%D0%BD%D0%BE%D1%81%D1%82%D1%8C-user), [PersonInfo](https://github.com/1SEP/gamification/wiki/Models#%D0%A1%D1%83%D1%89%D0%BD%D0%BE%D1%81%D1%82%D1%8C-authdata), [Post](https://github.com/1SEP/gamification/wiki/Models#%D0%A1%D1%83%D1%89%D0%BD%D0%BE%D1%81%D1%82%D1%8C-post)  описанных в файле [Models](https://github.com/1SEP/gamification/wiki/Models).

#### Статусы
* **200** - Запрос прошел удачно
* **400** - Синтаксическая ошибка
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
            "rating": "6.66",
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
* **You are not logged in** - попытка получения данных без авторизации
* **User with <id> is not found** - пользователь с запрашиваемым id не может быть найден
* **You do not have permissions** - не хватает привилегий
* **Syntax error** - синтаксическая ошибка в запросе

# Обновление данных пользователя
```
#!html
PUT: user/1.json
auth_token: 1234n45n
```

###Пример тела запроса
```json
{
        "PersonInfo": {
          "firstName": "Big",
          "lastName": "Russian",
          "patronymic": "Boss",
          "birthday": "10.02.1987",
          "posts": {
            "name": "Big Russian Boss",
            "description": "very good job",
          },
          "rating": "2.34",
          "role": "user",
          "photo":" URL path"
        },
  }
}
```

### Ответ сервера в формате json
#### Статусы
* **200** - Запрос прошел удачно
* **400** - Синтаксическая ошибка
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
        "rating": "2.34",
        "role":"user",
        "photo":"URL path"
      },
    }
}
```

В случае успешного обновления клиенту посылаються обратно данные, которые он изменил

#### Пример ответа с ошибкой
```json
{
  "meta":{
    "code": 403,
    "status":"error",
    "message": "description error",
  },
"data": "AuthorizationException"
}
```

Поле "message" может принимать следующие варианты значений:

* **You are not logged in** - попытка изменения без авторизации
* **User with <id> is not found** - пользователь с запрашиваемым id не может быть найден
* **You do not have permissions** - не хватает привилегий
* **Syntax error** - синтаксическая ошибка в запросе

Поле "data" может принимать следующие варианты значений:

* **AuthorizationException** - ошибка доступа
* **UserNotFoundException** - пользователь не найден
* **PermissionsException** - не хватает привилегий



# Удаление пользователя
```
#!html
DELETE: user/1
auth_token: 1T2O3K4E5N
```


### Ответ сервера в формате json
#### Статусы

* **200** - Запись удалена
* **401** - Попытка удаления без авторизации
* **400** - Пользователя не существует
* **403** - Не хватает привилегий на это

#### Пример ответа без ошибки

```json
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

Поле "message" может принимать следующие варианты значений:

* **You are not logged in** - попытка изменения без авторизации
* **User with <id> is not found** - пользователь с запрашиваемым id не может быть найден
* **You do not have permissions** - не хватает привилегий
* **Syntax error** - синтаксическая ошибка в запросе


Поле "data" может принимать следующие варианты значений:

* **AuthorizationException** - ошибка доступа
* **UserNotFoundException** - пользователь не найден
* **PermissionsException** - не хватает привилегий
<<<<<<< HEAD
=======

<<<<<<< HEAD

=======
=======
>>>>>>> bb9f8fd3e50adc25e6a06bacb6d2b409389f474d
>>>>>>> 2d460ba2c0d3d9c0b6d463f89f72003e0341ae5f
