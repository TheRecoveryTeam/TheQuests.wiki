## Содержание

* [Условности](#условности)
* [User](#user)
* [Quest](#quest)
* Card
* Scoreboard

## Условности

* Все пути начинаются с перфикса /api/

## User

#### POST `/user.create`

##### Request

```json
{
	"nickname": "ImechkoFamiliya",
	"email": "email@example.com",
	"password": "qwerty123"
}
```

##### Response OK :green_apple:

```json
{
	"nickname": "ImechkoFamiliya",
	"email": "email@example.com",
	"token": "token_string",
}
```

##### Response 400 :apple:

```json
{
	"code": "ERROR_CODE",
	"message": "Error message"
}
```

#### POST `/user.login`

##### Requset

```json
{
	"email": "email@example.com",
	"password": "qwerty123"
}
```

##### Response OK :green_apple:

```json
{
	"nickname": "ImechkoFamiliya",
	"email": "email@exapmle.com",
	"token": "token_stirng"
}
```

##### Response 400 :apple:

```json
{
	"code": "ERROR_CODE",
	"message": "error message",
}
```

#### POST `/user.logout`

##### Requst Empty

##### Response OK :green_apple:

#### POST `/user.edit`

##### Request

```json
{
	"email": "new.email@example.com",
	"nickname": "NewImechkoFamiliya",
}
```

##### Response OK :green_apple:

```json
{
	"email": "new.email@example.com",
	"nickname": "NewImechkoFamiliya",
}
```

##### Response 400 :apple:

```json
{
	"code": "ERROR_CODES",
	"message": "error message"
}
```

## Quest

#### POST `/quest.create`

#### POST `/quest.delete`

#### POST `/quest.edit`

#### GET `/quest.get`

#### GET `/quest.list`

#### GET `/quest.list_own`
