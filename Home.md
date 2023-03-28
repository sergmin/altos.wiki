# Протокол информационно-логического взаимодействия базовой земной станции с центром управления системой спутниковой связи "СКИФ"

# Аннотация

Данный документ содержит протокол информационно-логического взаимодействия базовой земной станции с центром управления системой спутниковой связи "СКИФ". Протокол определяет способ взаимодействия базовой земной станции (БЗС) и центра управления системой спутниковой связи (ЦУС).

# Обозначения и сокращения
  - БЗС: Базовая земная станция
  - ИЛВ: Информационно-логическое взаимодействие
  - ЦУС: Центр управления системой спутниковой связи

## Version: 1.0.0

### Terms of service
http://swagger.io/terms/

**Contact information:**  
sergm@nifti.unn.ru  

**License:** [Apache 2.0](http://www.apache.org/licenses/LICENSE-2.0.html)

[Спутниковая система связи "СКИФ"](https://ru.wikipedia.org/wiki/%D0%A1%D0%BA%D0%B8%D1%84_(%D1%81%D0%BF%D1%83%D1%82%D0%BD%D0%B8%D0%BA%D0%BE%D0%B2%D0%B0%D1%8F_%D1%81%D0%B8%D1%81%D1%82%D0%B5%D0%BC%D0%B0))
### /bzs/updateBZS

#### POST
##### Summary:

Задание режима работы БЗС

##### Description:

Задание режима работы БЗС

##### Responses

| Code | Description |
| ---- | ----------- |
| 200 | Успешное задание режима работы БЗС |
| 400 | Не удалось задать режим работы БЗС |
| 405 | Получено сообщение некорректного формата |

##### Security

| Security Schema | Scopes | |
| --- | --- | --- |
| petstore_auth | write:pets | read:pets |

### /bzs/getBZS

#### GET
##### Summary:

Запрос текущего состояния БЗС

##### Description:

Запрос текущего состояния БЗС

##### Responses

| Code | Description |
| ---- | ----------- |
| 200 | Успешное предоставление информации о текущем состоянии БЗС |
| 400 | Не удалось предоставить информацию о текущем состоянии БЗС |
| 405 | Получено сообщение некорректного формата |

##### Security

| Security Schema | Scopes | |
| --- | --- | --- |
| petstore_auth | write:pets | read:pets |

### /bzs/failureBZS

#### POST
##### Summary:

Уведомление об аварии БЗС

##### Description:

Зведомление об аварии БЗС

##### Responses

| Code | Description |
| ---- | ----------- |
| 200 | Успешная обработка уведомления об аварии БЗС |
| 400 | Не удалось обработать уведомление об аварии БЗС |
| 405 | Получено сообщение некорректного формата |

##### Security

| Security Schema | Scopes | |
| --- | --- | --- |
| petstore_auth | write:pets | read:pets |

### /user/login

#### GET
##### Summary:

Logs user into the system

##### Description:



##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| username | query | The user name for login | No | string |
| password | query | The password for login in clear text | No | string |

##### Responses

| Code | Description |
| ---- | ----------- |
| 200 | successful operation |
| 400 | Invalid username/password supplied |

### /user/logout

#### GET
##### Summary:

Logs out current logged in user session

##### Description:



##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |

##### Responses

| Code | Description |
| ---- | ----------- |
| default | successful operation |

### /user/{username}

#### GET
##### Summary:

Get user by user name

##### Description:



##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| username | path | The name that needs to be fetched. Use user1 for testing.  | Yes | string |

##### Responses

| Code | Description |
| ---- | ----------- |
| 200 | successful operation |
| 400 | Invalid username supplied |
| 404 | User not found |

#### PUT
##### Summary:

Update user

##### Description:

This can only be done by the logged in user.

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| username | path | name that need to be deleted | Yes | string |

##### Responses

| Code | Description |
| ---- | ----------- |
| default | successful operation |

#### DELETE
##### Summary:

Delete user

##### Description:

This can only be done by the logged in user.

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| username | path | The name that needs to be deleted | Yes | string |

##### Responses

| Code | Description |
| ---- | ----------- |
| 400 | Invalid username supplied |
| 404 | User not found |