[Admin Docs](/)

***

# Interface: InterfacePostCard

Defined in: src/utils/interfaces.ts:1596

Defines the structure for a post card.

## Properties

### attachmentURL?

> `optional` **attachmentURL**: `string`

Defined in: src/utils/interfaces.ts:1608

***

### body?

> `optional` **body**: `string`

Defined in: src/utils/interfaces.ts:1610

***

### commentCount

> **commentCount**: `number`

Defined in: src/utils/interfaces.ts:1612

***

### creator

> **creator**: `object`

Defined in: src/utils/interfaces.ts:1599

#### avatarURL?

> `optional` **avatarURL**: `string`

#### id

> **id**: `string`

#### name

> **name**: `string`

***

### downVoteCount

> **downVoteCount**: `number`

Defined in: src/utils/interfaces.ts:1614

***

### fetchPosts()

> **fetchPosts**: () => `Promise`\<`unknown`\>

Defined in: src/utils/interfaces.ts:1615

#### Returns

`Promise`\<`unknown`\>

***

### hasUserVoted

> **hasUserVoted**: [`VoteState`](../type-aliases/VoteState.md)

Defined in: src/utils/interfaces.ts:1604

***

### id

> **id**: `string`

Defined in: src/utils/interfaces.ts:1597

***

### isModalView?

> `optional` **isModalView**: `boolean`

Defined in: src/utils/interfaces.ts:1598

***

### mimeType?

> `optional` **mimeType**: `string`

Defined in: src/utils/interfaces.ts:1607

***

### pinnedAt?

> `optional` **pinnedAt**: `string`

Defined in: src/utils/interfaces.ts:1606

***

### postedAt

> **postedAt**: `string`

Defined in: src/utils/interfaces.ts:1605

***

### text

> **text**: `string`

Defined in: src/utils/interfaces.ts:1611

***

### title

> **title**: `string`

Defined in: src/utils/interfaces.ts:1609

***

### upVoteCount

> **upVoteCount**: `number`

Defined in: src/utils/interfaces.ts:1613
