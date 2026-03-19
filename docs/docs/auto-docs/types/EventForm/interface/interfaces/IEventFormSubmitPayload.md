[Admin Docs](/)

***

# Interface: IEventFormSubmitPayload

Defined in: src/types/EventForm/interface.ts:43

Payload interface for event form submission.
Extends base fields with ISO timestamp strings for API transmission.

## Extends

- `IEventFormBase`

## Properties

### allDay

> **allDay**: `boolean`

Defined in: src/types/EventForm/interface.ts:11

#### Inherited from

`IEventFormBase.allDay`

***

### createChat?

> `optional` **createChat**: `boolean`

Defined in: src/types/EventForm/interface.ts:25

#### Inherited from

`IEventFormBase.createChat`

***

### description

> **description**: `string`

Defined in: src/types/EventForm/interface.ts:9

#### Inherited from

`IEventFormBase.description`

***

### endAtISO

> **endAtISO**: `string`

Defined in: src/types/EventForm/interface.ts:45

***

### endDate

> **endDate**: `Date`

Defined in: src/types/EventForm/interface.ts:47

***

### isInviteOnly

> **isInviteOnly**: `boolean`

Defined in: src/types/EventForm/interface.ts:21

Determines if the event is accessible only by invitation.
Mutually exclusive with isPublic.

#### Inherited from

`IEventFormBase.isInviteOnly`

***

### isPublic

> **isPublic**: `boolean`

Defined in: src/types/EventForm/interface.ts:16

Determines if the event is visible to the entire community.
Often referred to as "Community Visible" in the UI.

#### Inherited from

`IEventFormBase.isPublic`

***

### isRegisterable

> **isRegisterable**: `boolean`

Defined in: src/types/EventForm/interface.ts:22

#### Inherited from

`IEventFormBase.isRegisterable`

***

### location

> **location**: `string`

Defined in: src/types/EventForm/interface.ts:10

#### Inherited from

`IEventFormBase.location`

***

### name

> **name**: `string`

Defined in: src/types/EventForm/interface.ts:8

#### Inherited from

`IEventFormBase.name`

***

### recurrenceRule

> **recurrenceRule**: [`InterfaceRecurrenceRule`](../../../../utils/recurrenceUtils/recurrenceTypes/interfaces/InterfaceRecurrenceRule.md)

Defined in: src/types/EventForm/interface.ts:24

#### Inherited from

`IEventFormBase.recurrenceRule`

***

### startAtISO

> **startAtISO**: `string`

Defined in: src/types/EventForm/interface.ts:44

***

### startDate

> **startDate**: `Date`

Defined in: src/types/EventForm/interface.ts:46
