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
	authorId: string;
}
```

```typescript
interface ResponceError {
	code: string;
	message: string;
}
```

#### POST `/quest.delete`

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
interface Requst {
	id: string;
}
```

```typescript
interface ResponseOK {
	id: string;
	text: string;
	description: string;
	imagePath: string;
	firstCardId: string | null;
	authorId: string | null;
}
```

#### GET `/quest.list`

 > query params

```typescript
interface Request {
	page: number;
	limit: number; // Max - 20
	authorId?: string;
	authorNickname?: string;
	asc?: boolean; // Если true, то от старых к новым 
}
```

```typescript
interface QuestShort {
	id: string;
	title: string;
	description: string;
}

interface ResponseOK {
	quests: Array<QuestShort>;
	hasMore: boolean;
}
```

## Card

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

#### POST `/card.delete`

```typescript
interface Request {
	id: string;
}
```

```typescript
interface ResponseOK {}
```

#### POST `/card.image_upload`

> multipart/form-data

```typescript
interface Request {
	id: string
	image: File;
}
```

```typescript
interface ResponseOK {
	imagePath: string;
}
```

#### GET `/card.get`

> qyery params

```typescript
interface Request {
	id: string;
}
```

```typescript
interface Response {
	title: string;
	imagePath: string;
	description?: string;
	variants?: Array<string>;
	type: 'choose' | 'input' | 'finish';
}
```

#### GET `/card.list`

> quesry params

```typescript
interface Request {
	questId: string;
}
```

```typescript
interface ResponseOK {
	Cards
}
```

#### POST `/card.links_upsert`

#### POST `/card.do_answer`
