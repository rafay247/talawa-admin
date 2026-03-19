[Admin Docs](/)

***

# Interface: IEventFormValues

Defined in: src/types/EventForm/interface.ts:32

Form values interface for event creation/editing.
Extends base fields with Date objects and time strings for form inputs.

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

### endDate

> **endDate**: `Date`

Defined in: src/types/EventForm/interface.ts:34

***

### endTime

> **endTime**: `string`

Defined in: src/types/EventForm/interface.ts:36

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

### startDate

> **startDate**: `Date`

Defined in: src/types/EventForm/interface.ts:33

***

### startTime

> **startTime**: `string`

Defined in: src/types/EventForm/interface.ts:35
