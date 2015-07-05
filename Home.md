Welcome to the gamification wiki!
================================

## Модель "Пользователь"


| Параметр            | Тип                  | Описание                    |
| -------------       | ---------------------|----------------------------------|
| `id`                | int                  | Идентификатор пользователя       |
| `passwordHash`      | String               | Хеш пароля                       |
| `login`             | String               | Email пользователя        |
| `firstName`         | String               | Имя                              |
| `lastName`          | String               | Фамилия                          |
| `rating`            | double               | Рейтинг пользователя в системе   |
| `birthday`          | String               | Дата рождения пользователя       |
| `publicTasks`       | List of Task         | Список открытых задач            |
| `privateTasks`      | List of Task         | Список скрытых задач             |
| `post`              | String               | Должность                        |
| `role`              | String               | Роль ползователя в системе       |
| `foto`              | URL                  | URL-адрес аватара                |
