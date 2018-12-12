## Содержание

* [Условности](#условности)
* [User](#user)
* [Quest](#quest)
* [Card](#card)
* Scoreboard

## Условности

* Все пути начинаются с перфикса `/api/`

## User

#### POST `/user.create`

**Как осуществляется регистрация пользователя**

Первым запросом идет `/user.create` c нижеописанными данными, в ответ возвращается id пользователя. Поскольку `nickname` осуствует, нужно его задать, отправив запрос `/user.edit`, задав `nickname`;

##### Request

```typescript
interface UserCreateRequest {
	email: string;
	password: string;
	nickname: string;
}

interface UserCreateResponseSuccess {
	id: string;
	token: string;
}

// Интерфейс ошибок
// Если ошибки в данном поле нет, то это значит, что оно было заполнено корректно
// Если какая-то неизвестная ошибка, то отдается пустой объект ошибки, а на фронте что-то отобразиться логичное должно
interface UserCreateResponse400 {
	// если на бэк отпралены пустые поля, то достаточно вернуть INCORRECT код 
	emailError?: 'INCORRECT' | 'ALREADY_TAKEN';
	nickname?: 'INCORRECT' | 'ALREADY_TAKEN';
	passwordError?: 'INCORRECT';
}
```

#### GET `/user.login_oauth2`


```typescript
// Изначально то, что приходит после редиректа
interface Request {
	code: string;
}

interface Response {
	id: string;
	email?: string;
	nickname: string;
	token: string;
	avatarPath?: string;
}

```


#### GET `/user.find_email`

> query params

```typescript
interface Request {
	email: string;
}
```

* В случае, если такой email занят, возвращается 201 :green_apple:
* Если такой email отсутствует в базе, возвращается 404 :apple:

#### GET `/user.find_nickname`

> query params

```typescript
interface Request {
	nickname: string;
}
```

* В случае, если такой nickname занят, возвращается 201 :green_apple:
* Если такой nickname отсутствует в базе, возвращается 404 :apple:

#### POST `/user.login`

```typescript
interface UserLoginRequest {
	email: string;
	password: string;
}

interface UserLoginReponseSuccess {
	id: string;
	email?: string;
	nickname: string;
	token: string;
	avatarPath?: string;
}

// Интерфейс ошибок
interface UserLoginResponse400 {
	// Если неверный логин или пароль
	passwordError?: 'INCRORRECT_CREDENTIALS';
}

```

#### GET `/user.check_auth`

> Передается токен в HTTP-заголовке

* В случае, если ОК возвращается 201 :green_apple:
* Если не ОК, возвращается 401 :apple:


#### POST `/user.logout`

##### Requst Empty

##### Response OK :green_apple:

#### POST `/user.edit`

##### Request

```typescript
interface UserEditRequest {
	nickanme: string;
}

// Поскольку фронт знает, какие данные отправлял, то в ответ достаточно отправить пустое тело ответа с кодом 201, это будет означать, что заданный nickname успешно записан
interface UserEditResponseSuccess {
	// empty	
}

interface UserEditResponseError400 {
	nicknameError?: 'INCORRECT' | 'ALREADY_TAKEN'
}
```

#### POST `/user.password_edit`

##### Request

```json
{
	"password": "example123",
	"newPassword": "example321New"
}
```

##### Response OK :green_apple:

```json
{
	"token": "example123token"
}
```

## Quest

#### POST `/quest.create`

>multipart/form-data

```typescript
interface Request {
	title: string;
	description: string;
	image: File;
        resources: Array<string>;
}
```

```typescript
interface ResponseOK {
	id: string;
	title: string;
	description: string;
	imagePath: string;
        resources: array<string>;
	firstCardId: string | null;
	authorNickname: string;
	playerCount: number;
}
```

```typescript
interface ResponceError {
	code: string;
	message: string;
}
```

#### POST `/quest.destroy`

```typescript
interface Request {
	id: string;
}
```

```typescript
interface ResponceOK {}
```

```typescript
interface ResponceError {
	code: string;
	message: string;
}
```

#### POST `/quest.edit`

```typescript
interface Request {
	id: string;
	title: string; // new title
	description: string; // new description
}
```

```typescript
interface ResponseOK {}
```

#### POST `/quest.edit_image`

> multipart/form-data

```typescript
interface Request {
	id: string;
	image: File;
}
```

```typescript
interface ResponseOK {
	imagePath: string;
}
```

#### GET `/quest.get`

> query params

```typescript
interface Request {
	id: string;
}
```

```typescript
interface ResponseOK {
	id: string;
	title: string;
	description: string;
	imagePath: string;
	currCardId: string | null; // Если квест завершен, то Id первой карточки
	authorNickname: string | null;
	playerCount: number;
	stage?: 'progress' | 'end';
	resources: Array<{
		answer: string;
		value: number;
	}>;
}
```

#### GET `/quest.resources`

> query params

```typescript
interface Request {
	id: string;
}

interface ResourceItem {
	name: string;
}

// Возвращает ресурсы текущего пользователя по данному квесту. Если квест еще не начат, то начальные ресурсы.
interface ResponseOK {
	resources: Array<ResourceItem>
}
```

#### GET `/quest.list`

 > query params

```typescript
interface Request {
	page: number;
	limit: number; // Max - 20
	authorId?: string;
	asc?: boolean; // Если true, то от старых к новым
	stage?: 'progress' | 'end'; // Если не указано, то данный фильтр не применяется
}
```

```typescript
interface QuestShort {
	id: string;
	title: string;
	description: string;
	authorNickname: string;
	playerCount: number;
	imagePath?: string;
}

interface ResponseOK {
	quests: Array<QuestShort>;
	hasMore: boolean;
}
```

## Card

#### POST `/card.add`
// TODO

#### POST `/card.edit`

```typescript
// TODO: или Upsert?
interface Request {
	// null if create new card
	id: string | null;
	questId: string;
	title: string;
	description?: string;
	type: 'choose' | 'input' | 'finish';
}

```

```typescript
interface ResponseOK {
	id: string;
}
```

// TODO

#### POST `/card.remove`

// TODO

#### GET `/card.get`

> query params

```typescript
interface Request {
	id: string;
}

interface ResponseOK {
	id: string;
	questId: string;
	title: string;
	imagePath?: string;
	description?: string;
	links?: Array<string>; // массив ответов
	type: 'choose' | 'input' | 'finish';
}
```

#### POST `/card.do_answer`

```typescript
interface Request {
	id: string;
	answer: string;
}

interface ResponseOK {
	nextCardId: string | null;
	resources: Array<{
		answer: string;
		value: number;
	}>;
}
```

#### GET `/card.list`

> query params

```typescript
interface Request {
	questId: string;
}

interface CardShort {
	id: stirng;
	title: string;
	description?: string;
	imagePath?: string;
}

interface ResponseOK {
	cards: Array<CardShort>;
}
```

#### POST `/card.links_upsert`

// TODO
