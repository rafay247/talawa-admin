[Admin Docs](/)

***

# Interface: InterfacePledgeInfoPG

Defined in: src/utils/interfaces.ts:1350

Defines the structure for pledge information with PostgreSQL-specific fields.

## Properties

### amount

> **amount**: `number`

Defined in: src/utils/interfaces.ts:1359

***

### campaign?

> `optional` **campaign**: `object`

Defined in: src/utils/interfaces.ts:1352

#### currencyCode

> **currencyCode**: `string`

#### endDate

> **endDate**: `Date`

#### goalAmount

> **goalAmount**: `number`

#### id

> **id**: `string`

#### name

> **name**: `string`

***

### createdAt

> **createdAt**: `string`

Defined in: src/utils/interfaces.ts:1361

***

### currencyCode

> **currencyCode**: `string`

Defined in: src/utils/interfaces.ts:1360

***

### id

> **id**: `string`

Defined in: src/utils/interfaces.ts:1351

***

### pledger

> **pledger**: [`InterfaceUserInfoPG`](InterfaceUserInfoPG.md)

Defined in: src/utils/interfaces.ts:1363

***

### updatedAt?

> `optional` **updatedAt**: `string`

Defined in: src/utils/interfaces.ts:1362
