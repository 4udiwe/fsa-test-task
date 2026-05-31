# Задача 3.1

## REST API

### Метод

```http
POST /api/v1/users/register
```

# Request

## Body

| Поле         | Тип    | Обязательное | Ограничения        |
| ------------ | ------ | ------------ | ------------------ |
| firstName    | string | Да           | 1-100 символов     |
| lastName     | string | Да           | 1-100 символов     |
| userName     | string | Да           | уникальный         |
| password     | string | Да           | минимум 8 символов |
| captchaToken | string | Да           | токен reCaptcha    |


# Пример запроса

```json
{
  "firstName": "Ivan",
  "lastName": "Petrov",
  "userName": "ivan.petrov",
  "password": "Qwerty123!",
  "captchaToken": "03AF..."
}
```

# Успешный ответ

### HTTP 201 Created

```json
{
  "userId": 10001,
  "userName": "ivan.petrov",
  "status": "CREATED",
  "message": "User Register Successfully"
}
```

# Ошибка существующего пользователя

### HTTP 409 Conflict

```json
{
  "code": "USER_EXISTS",
  "message": "User exists!"
}
```

# Ошибка пароля

### HTTP 400 Bad Request

```json
{
  "code": "INVALID_PASSWORD",
  "message": "Passwords must have at least one non alphanumeric character, one digit ('0'-'9'), one uppercase ('A'-'Z'), one lowercase ('a'-'z'), one special character and Password must be eight characters or longer."
}
```

# Ошибка капчи

### HTTP 400 Bad Request

```json
{
  "code": "CAPTCHA_FAILED",
  "message": "Please verify reCaptcha to register."
}
```

# Серверная ошибка

### HTTP 500

```json
{
  "code": "INTERNAL_ERROR",
  "message": "Unexpected server error."
}
```

# Задача 3.2

## Алгоритм работы бэкенда

```text
Получить запрос
      |
Проверить JSON
      |
Проверить обязательные поля
      |
Проверить длину имени
      |
Проверить длину фамилии
      |
Проверить username
      |
Проверить пароль
      |
Проверить reCaptcha
      |
Проверить существование пользователя
      |
Пользователь существует? --> Да ----> 409 USER_EXISTS
      |
     Нет
      |
Захешировать пароль
      |
Создать пользователя в БД
      |
Записать дату создания
      |
Зафиксировать транзакцию
      |
Вернуть 201 Created
```

## Детализация проверок

### Проверка пароля

Проверить наличие:

* минимальной длины в 8 символов;
* хотя бы одной цифры;
* хотя бы одной заглавной буквы;
* хотя бы одной строчной буквы;
* хотя бы одного спецсимвола.


### Проверка капчи

```text
Backend
      |
Отправляет captchaToken
      |
Google reCaptcha API
      |
Успешно?
    /    \
  Нет    Да
  |       |
400    Продолжение регистрации
```


### Создание пользователя

После успешных проверок:

1. пароль хешируется (bcrypt/argon2);
2. создаётся запись в таблице users;
3. сохраняются:

   * id;
   * first_name;
   * last_name;
   * username;
   * password_hash;
   * created_at;
4. возвращается ответ 201 Created.

