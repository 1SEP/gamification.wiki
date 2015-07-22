# Получение списка всех пользователей

Для получения списка всех пользователей отправляется GET запрос с параметром auth_token в хедере.

## Запрос

```
#!html
GET: /users.json
auth_token: 12324r52hj4hb5h
```


## Ответ сервера в формате json
В ответе передаються все поля сущностей [User](https://github.com/1SEP/gamification/wiki/Models#%D0%A1%D1%83%D1%89%D0%BD%D0%BE%D1%81%D1%82%D1%8C-user), [PersonInfo](https://github.com/1SEP/gamification/wiki/Models#%D0%A1%D1%83%D1%89%D0%BD%D0%BE%D1%81%D1%82%D1%8C-authdata), [Post](https://github.com/1SEP/gamification/wiki/Models#%D0%A1%D1%83%D1%89%D0%BD%D0%BE%D1%81%D1%82%D1%8C-post)  описанных в файле [Models](https://github.com/1SEP/gamification/wiki/Models).

### Коды ответа сервера
* **200** - Запрос прошел удачно
* **400** - синтаксическая ошибка
* **403** - не авторизован
* **404** - Не найдено
* **500** - Запрос не поддерживаеться

### Ответ сервера с ошибкой

```json
{
    "meta": {
        "code": "404",
        "status": "error",
        "message": "description of error"
    },
    "data": "AuthorizationException"
}
```

Поле "message" может принимать следующие варианты значений:

* **You are not logged in** - попытка получить доступ к API с неверным значением auth_token, либо без него
* **You do not have permissions** - не хватает привелегий
* **Syntax error** - синтаксическая ошибка в запросе

Поле "data" также может принимать несколько вариантов значений:

* **AuthorizationException** - ошибка доступа
* **PermissionsException** - не хватает привелегий

### Ответ сервера без ошибки

```json
{
    "meta": {
        "code": "200",
        "status": "success"
    },
    "data": [
        {
              "PersonInfo": {
                "firstName": "Big",
                "lastName": "Russian",
                "patronymic": "Boss",
                "birthday": "10.02.1987",
                "posts": {
                  "id": 1,
                  "name": "Big Russian Boss",
                  "description": "very good job",
                },
                "rating": "6.66",
                "role":"user",
                "photo":"URL path"
              },
        },
        {
              "PersonInfo": {
                "firstName": "Bigest",
                "lastName": "Russian",
                "patronymic": "Boss of Bosses",
                "birthday": "10.02.1987",
                "posts": {
                  "id": 2,
                  "name": "Big Russian Boss",
                  "description": "very good job",
                },
                "rating": "6.66",
                "role":"admin",
                "photo":"URL path"
              },
          }
    ]
}
```


# Получение пользователей по фильтру имени

```
#!html
GET: users/by_name.json?first_name=<Имя> & last_name=<фамилия> & patronymic=<отчество>
```

## Ответ сервера в формате json

В ответе передаются все поля сущностей [User](https://github.com/1SEP/gamification/wiki/Models#%D0%A1%D1%83%D1%89%D0%BD%D0%BE%D1%81%D1%82%D1%8C-user), [PersonInfo](https://github.com/1SEP/gamification/wiki/Models#%D0%A1%D1%83%D1%89%D0%BD%D0%BE%D1%81%D1%82%D1%8C-authdata), [Post](https://github.com/1SEP/gamification/wiki/Models#%D0%A1%D1%83%D1%89%D0%BD%D0%BE%D1%81%D1%82%D1%8C-post)  описанных в файле [Models](https://github.com/1SEP/gamification/wiki/Models).
### Коды ответа сервера
* **200** - Запрос прошел удачно
* **400** - синтаксическая ошибка
* **403** - не авторизован
* **404** - Не найдено
* **500** - Запрос не поддерживается

### Ответ сервера с ошибкой

```json
{
    "meta": {
        "code": "404",
        "status": "error",
        "message": "description of error"
    },
}
```

Поле "message" может принимать следующие варианты значений:

* **You are not logged in** - попытка получить доступ к API с неверным значением auth_token, либо без него
* **Syntax error** - синтаксическая ошибка в запросе
* **Not faund** - пользователей, удовлетворяющих условиям поиска не найдено

### Ответ сервера без ошибки
```json
{
    "meta": {
        "code": ""200,
        "status": "success",
    },
    "data":
      [
          {
                "PersonInfo": {
                  "firstName": "Big",
                  "lastName": "Russian",
                  "patronymic": "Boss",
                  "birthday": "10.02.1987",
                  "posts": {
                    "id": 1,
                    "name": "Big Russian Boss",
                    "description": "very good job",
                  },
                  "rating": "6.66",
                  "role":"user",
                  "photo":"URL path"
                },
          }
          {
                  "PersonInfo": {
                  "firstName": "Bigest",
                  "lastName": "Russian",
                  "patronymic": "Boss of Bosses",
                  "birthday": "10.02.1987",
                  "posts": {
                    "id": 2,
                    "name": "Big Russian Boss",
                    "description": "very good job",
                  },
                  "rating": "6.66",
                  "role":"admin",
                  "photo":"URL path"
                },
            }
      ]
    }
}
```
##### Примечание
* Не все поля фильтра могут быть заполнены. К примеру, если не заполнено ни одно поле, то возвращаеться массив всех пользователей
* Так как пользователей с таким именем может быть несколько, то возвращаеться массив пользователей



# Получение пользователей по фильтру должности

```
#!html
GET: users/by_post.json?post=<пост>
```

## Ответ сервера в формате json

В ответе передаются все поля сущностей [User](https://github.com/1SEP/gamification/wiki/Models#%D0%A1%D1%83%D1%89%D0%BD%D0%BE%D1%81%D1%82%D1%8C-user), [PersonInfo](https://github.com/1SEP/gamification/wiki/Models#%D0%A1%D1%83%D1%89%D0%BD%D0%BE%D1%81%D1%82%D1%8C-authdata), [Post](https://github.com/1SEP/gamification/wiki/Models#%D0%A1%D1%83%D1%89%D0%BD%D0%BE%D1%81%D1%82%D1%8C-post)  описанных в файле [Models](https://github.com/1SEP/gamification/wiki/Models).
### Коды ответа сервера
* **200** - Запрос прошел удачно
* **400** - синтаксическая ошибка
* **403** - не авторизован
* **404** - Не найдено
* **500** - Запрос не поддерживается

### Ответ сервера с ошибкой

```json
{
    "meta": {
        "code": "404",
        "status": "error",
        "message": "description of error"
    },
}
```

Поле "message" может принимать следующие варианты значений:

* **You are not logged in** - попытка получить доступ к API с неверным значением auth_token, либо без него
* **Syntax error** - синтаксическая ошибка в запросе
* **Not faund** - пользователей, удовлетворяющих условиям поиска не найдено

### Ответ сервера без ошибки
```json
{
    "meta": {
        "code": ""200,
        "status": "success",
    },
    "data":
      [
          {
                "PersonInfo": {
                  "firstName": "Big",
                  "lastName": "Russian",
                  "patronymic": "Boss",
                  "birthday": "10.02.1987",
                  "posts": {
                    "id": 1,
                    "name": "Big Russian Boss",
                    "description": "very good job",
                  },
                  "rating": "6.66",
                  "role":"user",
                  "photo":"URL path"
                },
          }
          {
                  "PersonInfo": {
                  "firstName": "Bigest",
                  "lastName": "Russian",
                  "patronymic": "Boss of Bosses",
                  "birthday": "10.02.1987",
                  "posts": {
                    "id": 1,
                    "name": "Big Russian Boss",
                    "description": "very good job",
                  },
                  "rating": "6.66",
                  "role":"admin",
                  "photo":"URL path"
                },
            }
      ]
    }
}
```

# Получение списка пользователей отсортированного по убыванию рейтинга


```
#!html
GET: users/sorted_by_rating.json
```

## Ответ сервера в формате json

В ответе передаются все поля сущностей [User](https://github.com/1SEP/gamification/wiki/Models#%D0%A1%D1%83%D1%89%D0%BD%D0%BE%D1%81%D1%82%D1%8C-user), [PersonInfo](https://github.com/1SEP/gamification/wiki/Models#%D0%A1%D1%83%D1%89%D0%BD%D0%BE%D1%81%D1%82%D1%8C-authdata), [Post](https://github.com/1SEP/gamification/wiki/Models#%D0%A1%D1%83%D1%89%D0%BD%D0%BE%D1%81%D1%82%D1%8C-post)  описанных в файле [Models](https://github.com/1SEP/gamification/wiki/Models).

### Коды ответа сервера
* **200** - Запрос прошел удачно
* **400** - синтаксическая ошибка
* **403** - не авторизован
* **500** - Запрос не поддерживается

### Ответ сервера с ошибкой

```json
{
    "meta": {
        "code": "404",
        "status": "error",
        "message": "description of error"
    },
}
```
Поле "message" может принимать следующие варианты значений:

* **You are not logged in** - попытка получить доступ к API с неверным значением auth_token, либо без него
* **Syntax error** - синтаксическая ошибка в запросе

### Ответ сервера без ошибки
```json
{
    "meta": {
        "code": "200",
        "status": "success",
    },
    "data":
      [
          {
                "PersonInfo": {
                  "firstName": "Big",
                  "lastName": "Russian",
                  "patronymic": "Boss",
                  "birthday": "10.02.1987",
                  "posts": {
                    "id": 1,
                    "name": "Big Russian Boss",
                    "description": "very good job",
                  },
                  "rating": "6.66",
                  "role":"user",
                  "photo":"URL path"
                },
          }
          {
                "PersonInfo": {
                  "firstName": "Bigest",
                  "lastName": "Russian",
                  "patronymic": "Boss of Bosses",
                  "birthday": "10.02.1987",
                  "posts": {
                    "id": 2,
                    "name": "Big Russian Boss",
                    "description": "very good job",
                  },
                  "rating": "6.00",
                  "role":"admin",
                  "photo":"URL path"
                },
            }
      ]
    }
}
```


# Получение отсортированного в алфавитном порядке списка пользователей


```
#!html
GET: users/sorted_by_abc.json
```

## Ответ сервера в формате json

В ответе передаються все поля сущностей [User](https://github.com/1SEP/gamification/wiki/Models#%D0%A1%D1%83%D1%89%D0%BD%D0%BE%D1%81%D1%82%D1%8C-user), [PersonInfo](https://github.com/1SEP/gamification/wiki/Models#%D0%A1%D1%83%D1%89%D0%BD%D0%BE%D1%81%D1%82%D1%8C-authdata), [Post](https://github.com/1SEP/gamification/wiki/Models#%D0%A1%D1%83%D1%89%D0%BD%D0%BE%D1%81%D1%82%D1%8C-post)  описанных в файле [Models](https://github.com/1SEP/gamification/wiki/Models).

### Коды ответа сервера
* **200** - Запрос прошел удачно
* **400** - синтаксическая ошибка
* **403** - не авторизован
* **500** - Запрос не поддерживаеться

### Ответ сервера с ошибкой

```json
{
    "meta": {
        "code": "404",
        "status": "error",
        "message": "description of error"
    },
}
```

Поле "message" может принимать следующие варианты значений:

* **You are not logged in** - попытка получить доступ к API с неверным значением auth_token, либо без него
* **Syntax error** - синтаксическая ошибка в запросе

### Ответ сервера без ошибки
```json
{
    "meta": {
        "code": ""200,
        "status": "success",
    },
    "data":
      [
          {
                "PersonInfo": {
                  "firstName": "Big",
                  "lastName": "Russian",
                  "patronymic": "Boss",
                  "birthday": "10.02.1987",
                  "posts": {
                    "id": 1,
                    "name": "Big Russian Boss",
                    "description": "very good job",
                  },
                  "rating": "6.66",
                  "role":"user",
                  "photo":"URL path"
                },
          }
          {
                  "PersonInfo": {
                  "firstName": "Bigest",
                  "lastName": "Russian",
                  "patronymic": "Boss of Bosses",
                  "birthday": "10.02.1987",
                  "posts": {
                    "id": 1,
                    "name": "Big Russian Boss",
                    "description": "very good job",
                  },
                  "rating": "6.66",
                  "role":"admin",
                  "photo":"URL path"
                },
            }
      ]
    }
}
```
