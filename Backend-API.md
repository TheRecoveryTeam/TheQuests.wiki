## Содержание

* [UserModelManager](#UserModelManager)
* [QuestModelManager](#QuestModelManager)
* [CardModelManager](#CardModelManager)

## UserModelManager

#### UserModelManager.Create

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

interface UserCreateResponse400 {
	error: 'NotEnoughData' | 'EmailAlreadyExist' |
               'NicknameAlreadyExist' | 'SessionCreationError' |
               'UserCreationError';
}
```

#### UserModelManager.Login

```typescript
interface UserLoginRequest {
	email: string;
	password: string;
}

interface UserLoginResponseSuccess {
	id: string;
	email: string;
	nickname: string;
	token: string;
}

interface UserLoginResponse400 {
	error: 'NotEnoughData' | 'IncorrectEmailOrPassword' | 
               'SessionCreationError';
}
```

#### UserModelManager.Logout

```typescript
interface UserLogoutRequest {
	email: string;
	password: string;
}
```

##### Response Success empty

```typescript
interface UserLogoutResponse400 {
	error: 'NotEnoughData' | 'IncorrectEmailOrPassword' | 
               'SessionDeleteError';
}
```

#### UserModelManager.Contains

```typescript
interface UserContainsRequest {
	[fieldName]: string
}
```

##### Response Success: bool