[Admin Docs](/)

***

# Interface: InterfaceGroupChatDetailsProps

Defined in: src/types/UserPortal/Chat/interface.ts:99

## Properties

### chat

> **chat**: [`Chat`](../type-aliases/Chat.md)

Defined in: src/types/UserPortal/Chat/interface.ts:102

***

### chatRefetch()

> **chatRefetch**: (`variables?`) => `Promise`\<`ApolloQueryResult`\<\{ `chat`: [`Chat`](../type-aliases/Chat.md); \}\>\>

Defined in: src/types/UserPortal/Chat/interface.ts:103

#### Parameters

##### variables?

`Partial`\<\{ `after?`: `string`; `beforeMessages?`: `string`; `first?`: `number`; `input`: \{ `id`: `string`; \}; `lastMessages?`: `number`; \}\>

#### Returns

`Promise`\<`ApolloQueryResult`\<\{ `chat`: [`Chat`](../type-aliases/Chat.md); \}\>\>

***

### groupChatDetailsModalisOpen

> **groupChatDetailsModalisOpen**: `boolean`

Defined in: src/types/UserPortal/Chat/interface.ts:101

***

### toggleGroupChatDetailsModal()

> **toggleGroupChatDetailsModal**: () => `void`

Defined in: src/types/UserPortal/Chat/interface.ts:100

#### Returns

`void`
