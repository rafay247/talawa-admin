[Admin Docs](/)

***

# Interface: IEventListCard

Defined in: src/types/Event/interface.ts:145

Props for EventListCard component.

`@remarks` Extends IEvent and adds optional refetchEvents callback.

## Extends

- [`IEvent`](IEvent.md)

## Properties

### allDay

> **allDay**: `boolean`

Defined in: src/types/Event/interface.ts:53

#### Inherited from

[`IEvent`](IEvent.md).[`allDay`](IEvent.md#allday)

***

### attendees

> **attendees**: `Partial`\<[`User`](../../type/type-aliases/User.md)\>[]

Defined in: src/types/Event/interface.ts:67

#### Inherited from

[`IEvent`](IEvent.md).[`attendees`](IEvent.md#attendees)

***

### averageFeedbackScore?

> `optional` **averageFeedbackScore**: `number`

Defined in: src/types/Event/interface.ts:69

#### Inherited from

[`IEvent`](IEvent.md).[`averageFeedbackScore`](IEvent.md#averagefeedbackscore)

***

### baseEvent?

> `optional` **baseEvent**: `object`

Defined in: src/types/Event/interface.ts:73

#### id

> **id**: `string`

#### Inherited from

[`IEvent`](IEvent.md).[`baseEvent`](IEvent.md#baseevent)

***

### createChat?

> `optional` **createChat**: `boolean`

Defined in: src/types/Event/interface.ts:66

#### Inherited from

[`IEvent`](IEvent.md).[`createChat`](IEvent.md#createchat)

***

### creator

> **creator**: `Partial`\<[`User`](../../type/type-aliases/User.md)\>

Defined in: src/types/Event/interface.ts:68

#### Inherited from

[`IEvent`](IEvent.md).[`creator`](IEvent.md#creator)

***

### description

> **description**: `string`

Defined in: src/types/Event/interface.ts:46

#### Inherited from

[`IEvent`](IEvent.md).[`description`](IEvent.md#description)

***

### endAt

> **endAt**: `string`

Defined in: src/types/Event/interface.ts:48

#### Inherited from

[`IEvent`](IEvent.md).[`endAt`](IEvent.md#endat)

***

### endDate?

> `optional` **endDate**: `string`

Defined in: src/types/Event/interface.ts:50

#### Inherited from

[`IEvent`](IEvent.md).[`endDate`](IEvent.md#enddate)

***

### endTime?

> `optional` **endTime**: `string`

Defined in: src/types/Event/interface.ts:52

#### Inherited from

[`IEvent`](IEvent.md).[`endTime`](IEvent.md#endtime)

***

### feedback?

> `optional` **feedback**: [`Feedback`](../../type/type-aliases/Feedback.md)[]

Defined in: src/types/Event/interface.ts:70

#### Inherited from

[`IEvent`](IEvent.md).[`feedback`](IEvent.md#feedback)

***

### hasExceptions?

> `optional` **hasExceptions**: `boolean`

Defined in: src/types/Event/interface.ts:78

#### Inherited from

[`IEvent`](IEvent.md).[`hasExceptions`](IEvent.md#hasexceptions)

***

### id

> **id**: `string`

Defined in: src/types/Event/interface.ts:43

#### Inherited from

[`IEvent`](IEvent.md).[`id`](IEvent.md#id)

***

### isInviteOnly

> **isInviteOnly**: `boolean`

Defined in: src/types/Event/interface.ts:65

Determines if the event is restricted to invited participants only.
When true, only invited users can see and access the event.

#### Inherited from

[`IEvent`](IEvent.md).[`isInviteOnly`](IEvent.md#isinviteonly)

***

### isPublic

> **isPublic**: `boolean`

Defined in: src/types/Event/interface.ts:59

Determines if the event is visible to the entire community.
Often referred to as "Community Visible" in the UI.

#### Inherited from

[`IEvent`](IEvent.md).[`isPublic`](IEvent.md#ispublic)

***

### isRecurringEventTemplate?

> `optional` **isRecurringEventTemplate**: `boolean`

Defined in: src/types/Event/interface.ts:72

#### Inherited from

[`IEvent`](IEvent.md).[`isRecurringEventTemplate`](IEvent.md#isrecurringeventtemplate)

***

### isRegisterable

> **isRegisterable**: `boolean`

Defined in: src/types/Event/interface.ts:60

#### Inherited from

[`IEvent`](IEvent.md).[`isRegisterable`](IEvent.md#isregisterable)

***

### key?

> `optional` **key**: `string`

Defined in: src/types/Event/interface.ts:42

#### Inherited from

[`IEvent`](IEvent.md).[`key`](IEvent.md#key)

***

### location

> **location**: `string`

Defined in: src/types/Event/interface.ts:44

#### Inherited from

[`IEvent`](IEvent.md).[`location`](IEvent.md#location)

***

### name

> **name**: `string`

Defined in: src/types/Event/interface.ts:45

#### Inherited from

[`IEvent`](IEvent.md).[`name`](IEvent.md#name)

***

### progressLabel?

> `optional` **progressLabel**: `string`

Defined in: src/types/Event/interface.ts:79

#### Inherited from

[`IEvent`](IEvent.md).[`progressLabel`](IEvent.md#progresslabel)

***

### recurrenceDescription?

> `optional` **recurrenceDescription**: `string`

Defined in: src/types/Event/interface.ts:81

#### Inherited from

[`IEvent`](IEvent.md).[`recurrenceDescription`](IEvent.md#recurrencedescription)

***

### recurrenceRule?

> `optional` **recurrenceRule**: [`InterfaceRecurrenceRule`](../../../../utils/recurrenceUtils/recurrenceTypes/interfaces/InterfaceRecurrenceRule.md)

Defined in: src/types/Event/interface.ts:82

#### Inherited from

[`IEvent`](IEvent.md).[`recurrenceRule`](IEvent.md#recurrencerule)

***

### refetchEvents()?

> `optional` **refetchEvents**: () => `void`

Defined in: src/types/Event/interface.ts:147

Optional callback to refresh the events list after modifications.

#### Returns

`void`

***

### sequenceNumber?

> `optional` **sequenceNumber**: `number`

Defined in: src/types/Event/interface.ts:76

#### Inherited from

[`IEvent`](IEvent.md).[`sequenceNumber`](IEvent.md#sequencenumber)

***

### startAt

> **startAt**: `string`

Defined in: src/types/Event/interface.ts:47

#### Inherited from

[`IEvent`](IEvent.md).[`startAt`](IEvent.md#startat)

***

### startDate?

> `optional` **startDate**: `string`

Defined in: src/types/Event/interface.ts:49

#### Inherited from

[`IEvent`](IEvent.md).[`startDate`](IEvent.md#startdate)

***

### startTime?

> `optional` **startTime**: `string`

Defined in: src/types/Event/interface.ts:51

#### Inherited from

[`IEvent`](IEvent.md).[`startTime`](IEvent.md#starttime)

***

### totalCount?

> `optional` **totalCount**: `number`

Defined in: src/types/Event/interface.ts:77

#### Inherited from

[`IEvent`](IEvent.md).[`totalCount`](IEvent.md#totalcount)

***

### userId?

> `optional` **userId**: `string`

Defined in: src/types/Event/interface.ts:54

#### Inherited from

[`IEvent`](IEvent.md).[`userId`](IEvent.md#userid)

***

### userRole?

> `optional` **userRole**: `string`

Defined in: src/types/Event/interface.ts:41

#### Inherited from

[`IEvent`](IEvent.md).[`userRole`](IEvent.md#userrole)
