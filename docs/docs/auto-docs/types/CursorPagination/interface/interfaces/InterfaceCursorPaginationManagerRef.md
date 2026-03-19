[Admin Docs](/)

***

# Interface: InterfaceCursorPaginationManagerRef\<TNode\>

Defined in: src/types/CursorPagination/interface.ts:185

## Type Parameters

### TNode

`TNode`

## Properties

### addItem()

> **addItem**: (`item`, `position?`) => `void`

Defined in: src/types/CursorPagination/interface.ts:186

#### Parameters

##### item

`TNode`

##### position?

`"start"` | `"end"`

#### Returns

`void`

***

### getItems()

> **getItems**: () => `TNode`[]

Defined in: src/types/CursorPagination/interface.ts:192

#### Returns

`TNode`[]

***

### removeItem()

> **removeItem**: (`predicate`) => `void`

Defined in: src/types/CursorPagination/interface.ts:187

#### Parameters

##### predicate

(`item`) => `boolean`

#### Returns

`void`

***

### updateItem()

> **updateItem**: (`predicate`, `updater`) => `void`

Defined in: src/types/CursorPagination/interface.ts:188

#### Parameters

##### predicate

(`item`) => `boolean`

##### updater

(`item`) => `TNode`

#### Returns

`void`
