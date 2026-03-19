[Admin Docs](/)

***

# Interface: InterfaceUserEventsGQL

Defined in: src/types/AdminPortal/UserDetails/UserEvent/interface.ts:49

Represents detailed event data returned by GraphQL,
including metadata, attendees, creator, and organization.

## Properties

### allDay

> **allDay**: `boolean`

Defined in: src/types/AdminPortal/UserDetails/UserEvent/interface.ts:55

***

### attendees

> **attendees**: [`InterfaceGQLUser`](InterfaceGQLUser.md)[]

Defined in: src/types/AdminPortal/UserDetails/UserEvent/interface.ts:63

***

### createdAt

> **createdAt**: `string`

Defined in: src/types/AdminPortal/UserDetails/UserEvent/interface.ts:60

***

### creator

> **creator**: [`InterfaceGQLUser`](InterfaceGQLUser.md) & `object`

Defined in: src/types/AdminPortal/UserDetails/UserEvent/interface.ts:65

#### Type Declaration

##### eventsAttended

> **eventsAttended**: [`InterfaceGQLEventLite`](InterfaceGQLEventLite.md)[]

***

### description

> **description**: `string`

Defined in: src/types/AdminPortal/UserDetails/UserEvent/interface.ts:52

***

### endAt

> **endAt**: `string`

Defined in: src/types/AdminPortal/UserDetails/UserEvent/interface.ts:54

***

### id

> **id**: `string`

Defined in: src/types/AdminPortal/UserDetails/UserEvent/interface.ts:50

***

### isPublic

> **isPublic**: `boolean`

Defined in: src/types/AdminPortal/UserDetails/UserEvent/interface.ts:57

***

### isRecurringEventTemplate

> **isRecurringEventTemplate**: `boolean`

Defined in: src/types/AdminPortal/UserDetails/UserEvent/interface.ts:58

***

### isRegisterable

> **isRegisterable**: `boolean`

Defined in: src/types/AdminPortal/UserDetails/UserEvent/interface.ts:59

***

### location

> **location**: `string`

Defined in: src/types/AdminPortal/UserDetails/UserEvent/interface.ts:56

***

### name

> **name**: `string`

Defined in: src/types/AdminPortal/UserDetails/UserEvent/interface.ts:51

***

### organization

> **organization**: [`InterfaceGQLOrganization`](InterfaceGQLOrganization.md)

Defined in: src/types/AdminPortal/UserDetails/UserEvent/interface.ts:69

***

### startAt

> **startAt**: `string`

Defined in: src/types/AdminPortal/UserDetails/UserEvent/interface.ts:53

***

### updatedAt

> **updatedAt**: `string`

Defined in: src/types/AdminPortal/UserDetails/UserEvent/interface.ts:61
