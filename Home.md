# TheQuests

* [Описание проекта](#Описание-проекта)
* [API](#API)
* [Сущности](#Сущности)
* [Распределение обязанностей](#Распределение-обязанностей)
* [Используемые технологии](#Используемые-технологии)
* [Инструкция сборки](#Инструкция-сборки)

***

## Описание проекта

## API

#### User

> Все пути начинаются с перфикса /api/

* POST edit user



## Сущности


### User

```typescript
interface User {
	id: string;
	nickname: string;
	email: string;
	password: string;
}
```

### Card

```typescript
interface Card {
	id: string;
	title: string;
	imagePath: string;
	description?: string;
	links?: { [answer: string]: string };
	type: 'choose' | 'input' | 'finish';
}
```

### Quest

```typescript
interface Quest {
	id: string;
	title: string;
	description: string;
	iconPath: string;
	firstCardId: string;
	authorId: string;
}
```

### History

```typescript
interface HistoryItem {
	questId: string;
	cardId: string;
}
```

```typescript
interface History {
	id: string;
	userId: string;
	quests: Array<HistoryItem>;
}
```

### Sessions

```typescript
interface Token {
	key: string;
	createdDate: string;
}
```

```typescript
interface Sessions {
	[userId: string]: Array<Token>;
}
```

## Распределение обязанностей

## Используемые технологии

### Backend

* БД - Mongo
* Boost
* Nginx

### Frontend

* Qt + QML

## Инструкция сборки