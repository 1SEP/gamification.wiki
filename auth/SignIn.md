#Авторизация и получение authToken
##Запрос
```
#!HTML
POST: /sign_in
email: named@example.com
password: 1488228FYM
```
Пример тело запроса отсутствует

####Примечание
**password** - не захешированный пароль, который в дальнейшем хешируеться и сравнивается с хешпаролем хранящимся в **passwordHash** сущности authData.



##Ответ сервера в формате json
### Статусы
* **200** - Авторизация прошла удачно.
* **400** - Ошибка авторизации.

### Ответ без ошибок
```json
{
  "meta":{
    "code": "200",
    "status": "success",
    "authToken": "authToken"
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


### Ответ с ошибкой
```json
{
    "meta": {
        "code": "400",
        "status": "error",
        "message": "Bad email"
    },
    "data": {
        "email": "named@example.com",
        "password": "aasdwqeqwea"
    }
}
```
Поле "message" может принимать следующие значения:

* **Incorrect email or password** - введена неправильная пара значений мыла и пароля
* **Empty email/password** - пустые значения мыла или пароля
