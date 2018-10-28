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
	"id": "useridstring",
	"token": "token_string",
	"expires": "20-19-1999"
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
	"id": "useridstring",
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
}
```

```typescript
interface ResponseOK {
	id: string;
	title: string;
	description: string;
	imagePath: string;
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

#### GET `/quest.detail`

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
}
```

#### GET `/quest.resources`

> query params

```typescript
interface Request {
	questId: string;
}

interface ResourceItem {
	type: number; // enum
	value: number;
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
interface Resquest {
	cardId: string;
}

interface ResponseOK {
	id: string;
	questId: string;
	title: string;
	imagePath?: string;
	description?: string;
	links?: {
		// ResourceItem см. в GET /quest.resources
		[answer: string] : Array<ResourceItem>;
	};
	type: 'choose' | 'input' | 'finish';
}
```

#### POST `/card.do_answer`

```typescript
interface Request {
	cardId: string;
	answer: string;
}

interface ResponseOK {
	nextCardId: stirng | null;
	// ResourceItem см. в GET /quest.resources
	resources: Array<ResourceItem>;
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
