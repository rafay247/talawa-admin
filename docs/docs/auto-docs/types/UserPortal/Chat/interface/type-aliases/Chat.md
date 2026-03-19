[Admin Docs](/)

***

# Type Alias: Chat

> **Chat** = `object`

Defined in: src/types/UserPortal/Chat/interface.ts:3

## Properties

### avatarMimeType?

> `optional` **avatarMimeType**: `string`

Defined in: src/types/UserPortal/Chat/interface.ts:7

***

### avatarURL?

> `optional` **avatarURL**: `string`

Defined in: src/types/UserPortal/Chat/interface.ts:8

***

### createdAt

> **createdAt**: `string`

Defined in: src/types/UserPortal/Chat/interface.ts:10

***

### creator?

> `optional` **creator**: `object`

Defined in: src/types/UserPortal/Chat/interface.ts:41

#### avatarMimeType?

> `optional` **avatarMimeType**: `string`

#### avatarURL?

> `optional` **avatarURL**: `string`

#### id

> **id**: `string`

#### name

> **name**: `string`

***

### description?

> `optional` **description**: `string`

Defined in: src/types/UserPortal/Chat/interface.ts:6

***

### firstUnreadMessageId?

> `optional` **firstUnreadMessageId**: `string`

Defined in: src/types/UserPortal/Chat/interface.ts:14

***

### hasUnread?

> `optional` **hasUnread**: `boolean`

Defined in: src/types/UserPortal/Chat/interface.ts:13

***

### id

> **id**: `string`

Defined in: src/types/UserPortal/Chat/interface.ts:4

***

### isGroup

> **isGroup**: `boolean`

Defined in: src/types/UserPortal/Chat/interface.ts:9

***

### lastMessage?

> `optional` **lastMessage**: `object`

Defined in: src/types/UserPortal/Chat/interface.ts:15

#### body

> **body**: `string`

#### createdAt

> **createdAt**: `string`

#### creator

> **creator**: `object`

##### creator.avatarMimeType?

> `optional` **avatarMimeType**: `string`

##### creator.avatarURL?

> `optional` **avatarURL**: `string`

##### creator.id

> **id**: `string`

##### creator.name

> **name**: `string`

#### id

> **id**: `string`

#### parentMessage?

> `optional` **parentMessage**: `object`

##### parentMessage.body

> **body**: `string`

##### parentMessage.createdAt

> **createdAt**: `string`

##### parentMessage.creator

> **creator**: `object`

##### parentMessage.creator.id

> **id**: `string`

##### parentMessage.creator.name

> **name**: `string`

##### parentMessage.id

> **id**: `string`

#### updatedAt?

> `optional` **updatedAt**: `string` \| `null`

***

### members?

> `optional` **members**: `object`

Defined in: src/types/UserPortal/Chat/interface.ts:53

#### edges

> **edges**: `object`[]

***

### messages?

> `optional` **messages**: `object`

Defined in: src/types/UserPortal/Chat/interface.ts:67

#### edges

> **edges**: `object`[]

***

### name

> **name**: `string`

Defined in: src/types/UserPortal/Chat/interface.ts:5

***

### organization?

> `optional` **organization**: `object`

Defined in: src/types/UserPortal/Chat/interface.ts:36

#### countryCode?

> `optional` **countryCode**: `string`

#### id

> **id**: `string`

#### name

> **name**: `string`

***

### unreadMessagesCount?

> `optional` **unreadMessagesCount**: `number`

Defined in: src/types/UserPortal/Chat/interface.ts:12

***

### updatedAt?

> `optional` **updatedAt**: `string` \| `null`

Defined in: src/types/UserPortal/Chat/interface.ts:11

***

### updater?

> `optional` **updater**: `object`

Defined in: src/types/UserPortal/Chat/interface.ts:47

#### avatarMimeType?

> `optional` **avatarMimeType**: `string`

#### avatarURL?

> `optional` **avatarURL**: `string`

#### id

> **id**: `string`

#### name

> **name**: `string`
