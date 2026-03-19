[Admin Docs](/)

***

# Interface: InterfaceEventVolunteerInfo

Defined in: src/utils/interfaces.ts:1701

Defines the structure for event volunteer information.

## Properties

### createdAt

> **createdAt**: `string`

Defined in: src/utils/interfaces.ts:1709

***

### creator

> **creator**: [`InterfaceUserInfoPG`](InterfaceUserInfoPG.md)

Defined in: src/utils/interfaces.ts:1722

***

### event

> **event**: `object`

Defined in: src/utils/interfaces.ts:1712

#### baseEvent?

> `optional` **baseEvent**: `object`

##### baseEvent.id

> **id**: `string`

#### id

> **id**: `string`

#### name

> **name**: `string`

#### recurrenceRule?

> `optional` **recurrenceRule**: `object`

##### recurrenceRule.id

> **id**: `string`

***

### groups

> **groups**: `object`[]

Defined in: src/utils/interfaces.ts:1724

#### description

> **description**: `string`

#### id

> **id**: `string`

#### name

> **name**: `string`

#### volunteers

> **volunteers**: `object`[]

***

### hasAccepted

> **hasAccepted**: `boolean`

Defined in: src/utils/interfaces.ts:1703

***

### hoursVolunteered

> **hoursVolunteered**: `number`

Defined in: src/utils/interfaces.ts:1705

***

### id

> **id**: `string`

Defined in: src/utils/interfaces.ts:1702

***

### isInstanceException

> **isInstanceException**: `boolean`

Defined in: src/utils/interfaces.ts:1708

***

### isPublic

> **isPublic**: `boolean`

Defined in: src/utils/interfaces.ts:1706

***

### isTemplate

> **isTemplate**: `boolean`

Defined in: src/utils/interfaces.ts:1707

***

### updatedAt

> **updatedAt**: `string`

Defined in: src/utils/interfaces.ts:1710

***

### updater

> **updater**: [`InterfaceUserInfoPG`](InterfaceUserInfoPG.md)

Defined in: src/utils/interfaces.ts:1723

***

### user

> **user**: [`InterfaceUserInfoPG`](InterfaceUserInfoPG.md)

Defined in: src/utils/interfaces.ts:1711

***

### volunteerStatus

> **volunteerStatus**: `"accepted"` \| `"rejected"` \| `"pending"`

Defined in: src/utils/interfaces.ts:1704
