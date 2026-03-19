[Admin Docs](/)

***

# Interface: IEvent

Defined in: src/types/Event/interface.ts:40

## Extended by

- [`IEventListCard`](IEventListCard.md)

## Properties

### allDay

> **allDay**: `boolean`

Defined in: src/types/Event/interface.ts:53

***

### attendees

> **attendees**: `Partial`\<[`User`](../../type/type-aliases/User.md)\>[]

Defined in: src/types/Event/interface.ts:67

***

### averageFeedbackScore?

> `optional` **averageFeedbackScore**: `number`

Defined in: src/types/Event/interface.ts:69

***

### baseEvent?

> `optional` **baseEvent**: `object`

Defined in: src/types/Event/interface.ts:73

#### id

> **id**: `string`

***

### createChat?

> `optional` **createChat**: `boolean`

Defined in: src/types/Event/interface.ts:66

***

### creator

> **creator**: `Partial`\<[`User`](../../type/type-aliases/User.md)\>

Defined in: src/types/Event/interface.ts:68

***

### description

> **description**: `string`

Defined in: src/types/Event/interface.ts:46

***

### endAt

> **endAt**: `string`

Defined in: src/types/Event/interface.ts:48

***

### endDate?

> `optional` **endDate**: `string`

Defined in: src/types/Event/interface.ts:50

***

### endTime?

> `optional` **endTime**: `string`

Defined in: src/types/Event/interface.ts:52

***

### feedback?

> `optional` **feedback**: [`Feedback`](../../type/type-aliases/Feedback.md)[]

Defined in: src/types/Event/interface.ts:70

***

### hasExceptions?

> `optional` **hasExceptions**: `boolean`

Defined in: src/types/Event/interface.ts:78

***

### id

> **id**: `string`

Defined in: src/types/Event/interface.ts:43

***

### isInviteOnly

> **isInviteOnly**: `boolean`

Defined in: src/types/Event/interface.ts:65

Determines if the event is restricted to invited participants only.
When true, only invited users can see and access the event.

***

### isPublic

> **isPublic**: `boolean`

Defined in: src/types/Event/interface.ts:59

Determines if the event is visible to the entire community.
Often referred to as "Community Visible" in the UI.

***

### isRecurringEventTemplate?

> `optional` **isRecurringEventTemplate**: `boolean`

Defined in: src/types/Event/interface.ts:72

***

### isRegisterable

> **isRegisterable**: `boolean`

Defined in: src/types/Event/interface.ts:60

***

### key?

> `optional` **key**: `string`

Defined in: src/types/Event/interface.ts:42

***

### location

> **location**: `string`

Defined in: src/types/Event/interface.ts:44

***

### name

> **name**: `string`

Defined in: src/types/Event/interface.ts:45

***

### progressLabel?

> `optional` **progressLabel**: `string`

Defined in: src/types/Event/interface.ts:79

***

### recurrenceDescription?

> `optional` **recurrenceDescription**: `string`

Defined in: src/types/Event/interface.ts:81

***

### recurrenceRule?

> `optional` **recurrenceRule**: [`InterfaceRecurrenceRule`](../../../../utils/recurrenceUtils/recurrenceTypes/interfaces/InterfaceRecurrenceRule.md)

Defined in: src/types/Event/interface.ts:82

***

### sequenceNumber?

> `optional` **sequenceNumber**: `number`

Defined in: src/types/Event/interface.ts:76

***

### startAt

> **startAt**: `string`

Defined in: src/types/Event/interface.ts:47

***

### startDate?

> `optional` **startDate**: `string`

Defined in: src/types/Event/interface.ts:49

***

### startTime?

> `optional` **startTime**: `string`

Defined in: src/types/Event/interface.ts:51

***

### totalCount?

> `optional` **totalCount**: `number`

Defined in: src/types/Event/interface.ts:77

***

### userId?

> `optional` **userId**: `string`

Defined in: src/types/Event/interface.ts:54

***

### userRole?

> `optional` **userRole**: `string`

Defined in: src/types/Event/interface.ts:41
