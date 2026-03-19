[Admin Docs](/)

***

# Interface: InterfaceVolunteerMembership

Defined in: src/utils/interfaces.ts:1773

Defines the structure for volunteer membership information.

## Properties

### createdAt

> **createdAt**: `string`

Defined in: src/utils/interfaces.ts:1776

***

### createdBy

> **createdBy**: `object`

Defined in: src/utils/interfaces.ts:1802

#### id

> **id**: `string`

#### name

> **name**: `string`

***

### event

> **event**: `object`

Defined in: src/utils/interfaces.ts:1778

#### endAt

> **endAt**: `string`

#### id

> **id**: `string`

#### name

> **name**: `string`

#### recurrenceRule?

> `optional` **recurrenceRule**: `object`

##### recurrenceRule.id

> **id**: `string`

#### startAt

> **startAt**: `string`

***

### group?

> `optional` **group**: `object`

Defined in: src/utils/interfaces.ts:1798

#### id

> **id**: `string`

#### name

> **name**: `string`

***

### id

> **id**: `string`

Defined in: src/utils/interfaces.ts:1774

***

### status

> **status**: `string`

Defined in: src/utils/interfaces.ts:1775

***

### updatedAt

> **updatedAt**: `string`

Defined in: src/utils/interfaces.ts:1777

***

### updatedBy

> **updatedBy**: `object`

Defined in: src/utils/interfaces.ts:1806

#### id

> **id**: `string`

#### name

> **name**: `string`

***

### volunteer

> **volunteer**: `object`

Defined in: src/utils/interfaces.ts:1787

#### hasAccepted

> **hasAccepted**: `boolean`

#### hoursVolunteered

> **hoursVolunteered**: `number`

#### id

> **id**: `string`

#### user

> **user**: `object`

##### user.avatarURL?

> `optional` **avatarURL**: `string`

##### user.emailAddress

> **emailAddress**: `string`

##### user.id

> **id**: `string`

##### user.name

> **name**: `string`
