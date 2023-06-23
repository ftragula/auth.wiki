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