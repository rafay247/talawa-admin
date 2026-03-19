[Admin Docs](/)

***

# Interface: InterfaceOrgSelectorProps

Defined in: src/types/Auth/OrgSelector/interface.ts:19

Props for the OrgSelector component.

## Remarks

This component is designed for Phase 2 UI implementation.
Integration with validators will be handled in Phase 2b.

## Properties

### disabled?

> `optional` **disabled**: `boolean`

Defined in: src/types/Auth/OrgSelector/interface.ts:36

Whether the selector is disabled

***

### error?

> `optional` **error**: `string`

Defined in: src/types/Auth/OrgSelector/interface.ts:30

Error message to display - null or undefined means no error

***

### label?

> `optional` **label**: `string`

Defined in: src/types/Auth/OrgSelector/interface.ts:42

Optional custom label text - defaults to "Organization"

***

### onChange()

> **onChange**: (`orgId`) => `void`

Defined in: src/types/Auth/OrgSelector/interface.ts:27

Callback invoked when the selected organization changes

#### Parameters

##### orgId

`string`

#### Returns

`void`

***

### options

> **options**: [`InterfaceOrgOption`](InterfaceOrgOption.md)[]

Defined in: src/types/Auth/OrgSelector/interface.ts:21

Array of available organizations to select from

***

### required?

> `optional` **required**: `boolean`

Defined in: src/types/Auth/OrgSelector/interface.ts:39

Whether the field is required - shows asterisk if true

***

### testId?

> `optional` **testId**: `string`

Defined in: src/types/Auth/OrgSelector/interface.ts:33

Test ID for testing purposes

***

### value?

> `optional` **value**: `string`

Defined in: src/types/Auth/OrgSelector/interface.ts:24

Currently selected organization ID
