[Admin Docs](/)

***

# Interface: InterfaceEventCardProps

Defined in: src/types/UserPortal/EventCard/interface.ts:6

Interface for EventCard component props.

## Properties

### allDay?

> `optional` **allDay**: `boolean`

Defined in: src/types/UserPortal/EventCard/interface.ts:24

Whether the event is all day

***

### attendees

> **attendees**: `Partial`\<[`User`](../../../../Event/type/type-aliases/User.md)\>[]

Defined in: src/types/UserPortal/EventCard/interface.ts:32

List of users attending the event

***

### creator

> **creator**: `Partial`\<[`User`](../../../../Event/type/type-aliases/User.md)\>

Defined in: src/types/UserPortal/EventCard/interface.ts:30

Information about the user who created the event

***

### description

> **description**: `string`

Defined in: src/types/UserPortal/EventCard/interface.ts:12

Detailed description of the event

***

### endAt

> **endAt**: `string`

Defined in: src/types/UserPortal/EventCard/interface.ts:18

ISO string for the event end date/time (nullable for all-day events)

***

### endDate?

> `optional` **endDate**: `string`

Defined in: src/types/UserPortal/EventCard/interface.ts:22

Date string (YYYY-MM-DD) for all-day event end

***

### endTime?

> `optional` **endTime**: `string`

Defined in: src/types/UserPortal/EventCard/interface.ts:28

formatted end time string (optional)

***

### id

> **id**: `string`

Defined in: src/types/UserPortal/EventCard/interface.ts:8

Unique identifier for the event

***

### isInviteOnly

> **isInviteOnly**: `boolean`

Defined in: src/types/UserPortal/EventCard/interface.ts:37

Determines if the event is restricted to invited participants only.
When true, only invited users can see and access the event.

***

### location

> **location**: `string`

Defined in: src/types/UserPortal/EventCard/interface.ts:14

Physical or virtual location of the event

***

### name

> **name**: `string`

Defined in: src/types/UserPortal/EventCard/interface.ts:10

Name or title of the event

***

### startAt

> **startAt**: `string`

Defined in: src/types/UserPortal/EventCard/interface.ts:16

ISO string for the event start date/time (nullable for all-day events)

***

### startDate?

> `optional` **startDate**: `string`

Defined in: src/types/UserPortal/EventCard/interface.ts:20

Date string (YYYY-MM-DD) for all-day event start

***

### startTime?

> `optional` **startTime**: `string`

Defined in: src/types/UserPortal/EventCard/interface.ts:26

formatted start time string (optional)
