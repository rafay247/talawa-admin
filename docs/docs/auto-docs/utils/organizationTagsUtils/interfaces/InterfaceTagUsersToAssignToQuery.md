[Admin Docs](/)

***

# Interface: InterfaceTagUsersToAssignToQuery

Defined in: src/utils/organizationTagsUtils.ts:122

## Extends

- `InterfaceBaseQueryResult`

## Properties

### data?

> `optional` **data**: `object`

Defined in: src/utils/organizationTagsUtils.ts:123

#### getUsersToAssignTo

> **getUsersToAssignTo**: [`InterfaceQueryUserTagsMembersToAssignTo`](../../interfaces/interfaces/InterfaceQueryUserTagsMembersToAssignTo.md)

***

### error?

> `optional` **error**: `ApolloError`

Defined in: src/utils/organizationTagsUtils.ts:61

#### Inherited from

`InterfaceBaseQueryResult.error`

***

### fetchMore()

> **fetchMore**: (`options`) => `void`

Defined in: src/utils/organizationTagsUtils.ts:126

#### Parameters

##### options

`InterfaceBaseFetchMoreOptions`\<\{ `getUsersToAssignTo`: [`InterfaceQueryUserTagsMembersToAssignTo`](../../interfaces/interfaces/InterfaceQueryUserTagsMembersToAssignTo.md); \}\>

#### Returns

`void`

***

### loading

> **loading**: `boolean`

Defined in: src/utils/organizationTagsUtils.ts:60

#### Inherited from

`InterfaceBaseQueryResult.loading`

***

### refetch()?

> `optional` **refetch**: () => `void`

Defined in: src/utils/organizationTagsUtils.ts:62

#### Returns

`void`

#### Inherited from

`InterfaceBaseQueryResult.refetch`
