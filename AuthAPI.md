## AuthV1 - API для работы с токенами (получение, обновление) на основе jwt
### GetRefreshToken - получение рефреш токена.
#### Входные параметры:
GetRefreshTokenRequest
* username - имя пользователя
* password - пароль пользователя
#### Выходные параметры:
GetRefreshTokenResponse
* refresh_token - рефреш токен

### GetAccessToken - получение токена доступа.
#### Входные параметры:
GetAccessTokenRequest
* refresh_token - рефреш токен
#### Выходные параметры:
GetAccessTokenResponse
* access_token - токен доступа

### UpdateRefreshToken - обновление рефреш токена.
#### Входные параметры:
UpdateRefreshTokenRequest
* old_token - старый рефреш токен
#### Выходные параметры:
UpdateRefreshTokenResponse
* new_token - новый рефреш токен

## AccessV1 - API для проверки доступа к определённому методу
### Check - проверка доступа пользователя к методу.
#### Входные параметры
CheckRequest
* endpoint_address - адрес метода
#### Выходные параметры
В ответ ручка возвращает пустое сообщение, в случае успешной проверки. Или ошибку, в случае отказа предоставить доступ.

## UserV1 - API для работы с пользователями (создание, удаление, обновление, получение)
### Create - создание пользователя.
#### Входные параметры
CreateRequest
* info - информация о пользователе (структура с полями):
  * username - имя пользователя
  * email - электронная почта пользователя
  * password - пароль пользователя
  * role - роль пользователя (enum)
  * department - подразделение пользователя (oneof)
     * Development
         * grade - грейд пользователя
         * language - технология, с которой работает пользователь
         * rate - вид трудового договора (enum)
* password_confirm - подтверждение пароля
#### Выходные параметры
CreateResponse
* id - id созданного пользователя

### Get - получение пользователя.
#### Входные параметры
GetRequest
* username - имя пользователя
#### Выходные параметры
GetResponse
* info - информация о пользователе (поля описаны в CreateRequest)
* created_at - время создания
* updated_at - время обновления

### Update - обновление пользователя.
#### Входные параметры
UpdateRequest
* username - имя пользователя
* info - информация о пользователе (поля описаны в CreateRequest)
#### Выходные параметры
UpdateResponse
* id - id обновленного пользователя

### Delete - удаление пользователя.
#### Входные параметры
DeleteRequest
* username - имя пользователя
#### Выходные параметры
DeleteResponse
* affected_rows - количество изменённых строк

