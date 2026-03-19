[Admin Docs](/)

***

# Interface: InterfaceQueryOrganizationsListObject

Defined in: src/utils/interfaces.ts:475

Defines the structure for an organization object returned from a query.

## Properties

### address

> **address**: [`InterfaceAddress`](InterfaceAddress.md)

Defined in: src/utils/interfaces.ts:485

***

### admins

> **admins**: `object`[]

Defined in: src/utils/interfaces.ts:494

#### \_id

> **\_id**: `string`

#### createdAt

> **createdAt**: `string`

#### email

> **email**: `string`

#### firstName

> **firstName**: `string`

#### lastName

> **lastName**: `string`

***

### blockedUsers

> **blockedUsers**: `object`[]

Defined in: src/utils/interfaces.ts:509

#### \_id

> **\_id**: `string`

#### email

> **email**: `string`

#### firstName

> **firstName**: `string`

#### lastName

> **lastName**: `string`

***

### creator

> **creator**: `object`

Defined in: src/utils/interfaces.ts:478

#### email

> **email**: `string`

#### firstName

> **firstName**: `string`

#### lastName

> **lastName**: `string`

***

### description

> **description**: `string`

Defined in: src/utils/interfaces.ts:484

***

### id

> **id**: `string`

Defined in: src/utils/interfaces.ts:476

***

### image

> **image**: `string`

Defined in: src/utils/interfaces.ts:477

***

### members

> **members**: `object`[]

Defined in: src/utils/interfaces.ts:488

#### \_id

> **\_id**: `string`

#### email

> **email**: `string`

#### firstName

> **firstName**: `string`

#### lastName

> **lastName**: `string`

***

### membershipRequests

> **membershipRequests**: `object`[]

Defined in: src/utils/interfaces.ts:501

#### \_id

> **\_id**: `string`

#### user

> **user**: `object`

##### user.email

> **email**: `string`

##### user.firstName

> **firstName**: `string`

##### user.lastName

> **lastName**: `string`

***

### name

> **name**: `string`

Defined in: src/utils/interfaces.ts:483

***

### userRegistrationRequired

> **userRegistrationRequired**: `boolean`

Defined in: src/utils/interfaces.ts:486

***

### visibleInSearch

> **visibleInSearch**: `boolean`

Defined in: src/utils/interfaces.ts:487
