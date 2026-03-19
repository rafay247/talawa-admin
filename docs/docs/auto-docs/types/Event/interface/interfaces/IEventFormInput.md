[Admin Docs](/)

***

# Interface: IEventFormInput

Defined in: src/types/Event/interface.ts:277

UI/form-friendly input for event creation.

This model may contain date-only fields (`startDate`, `endDate`) for all-day
workflows and is intentionally mapped to GraphQL's strict mutation input via
`mapCreateEventInputToMutationInput` before calling `CreateEvent`.

## Properties

### allDay

> **allDay**: `boolean`

Defined in: src/types/Event/interface.ts:284

***

### description?

> `optional` **description**: `string`

Defined in: src/types/Event/interface.ts:292

***

### endAt?

> `optional` **endAt**: `string`

Defined in: src/types/Event/interface.ts:280

***

### endDate?

> `optional` **endDate**: `string`

Defined in: src/types/Event/interface.ts:282

***

### isInviteOnly

> **isInviteOnly**: `boolean`

Defined in: src/types/Event/interface.ts:291

***

### isPublic

> **isPublic**: `boolean`

Defined in: src/types/Event/interface.ts:289

Determines if the event is visible to the entire community.
Often referred to as "Community Visible" in the UI.

***

### isRegisterable

> **isRegisterable**: `boolean`

Defined in: src/types/Event/interface.ts:290

***

### location?

> `optional` **location**: `string`

Defined in: src/types/Event/interface.ts:293

***

### name

> **name**: `string`

Defined in: src/types/Event/interface.ts:278

***

### organizationId

> **organizationId**: `string`

Defined in: src/types/Event/interface.ts:283

***

### recurrence?

> `optional` **recurrence**: `Omit`\<[`InterfaceRecurrenceRule`](../../../../utils/recurrenceUtils/recurrenceTypes/interfaces/InterfaceRecurrenceRule.md), `"endDate"`\> & `object`

Defined in: src/types/Event/interface.ts:294

#### Type Declaration

##### endDate?

> `optional` **endDate**: `string`

***

### startAt?

> `optional` **startAt**: `string`

Defined in: src/types/Event/interface.ts:279

***

### startDate?

> `optional` **startDate**: `string`

Defined in: src/types/Event/interface.ts:281
