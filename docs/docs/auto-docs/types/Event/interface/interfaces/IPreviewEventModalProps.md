[Admin Docs](/)

***

# Interface: IPreviewEventModalProps

Defined in: src/types/Event/interface.ts:159

## Properties

### allDayChecked

> **allDayChecked**: `boolean`

Defined in: src/types/Event/interface.ts:170

***

### customRecurrenceModalIsOpen?

> `optional` **customRecurrenceModalIsOpen**: `boolean`

Defined in: src/types/Event/interface.ts:197

***

### eventEndDate

> **eventEndDate**: `Date`

Defined in: src/types/Event/interface.ts:167

***

### eventListCardProps

> **eventListCardProps**: [`IEventListCard`](IEventListCard.md)

Defined in: src/types/Event/interface.ts:160

***

### eventModalIsOpen

> **eventModalIsOpen**: `boolean`

Defined in: src/types/Event/interface.ts:161

***

### eventStartDate

> **eventStartDate**: `Date`

Defined in: src/types/Event/interface.ts:166

***

### formState

> **formState**: `object`

Defined in: src/types/Event/interface.ts:178

#### endTime

> **endTime**: `string`

#### eventDescription

> **eventDescription**: `string`

#### location

> **location**: `string`

#### name

> **name**: `string`

#### startTime

> **startTime**: `string`

***

### handleEventUpdate()

> **handleEventUpdate**: () => `Promise`\<`void`\>

Defined in: src/types/Event/interface.ts:193

#### Returns

`Promise`\<`void`\>

***

### hideCustomRecurrenceModal()?

> `optional` **hideCustomRecurrenceModal**: () => `void`

Defined in: src/types/Event/interface.ts:201

#### Returns

`void`

***

### hideViewModal()

> **hideViewModal**: () => `void`

Defined in: src/types/Event/interface.ts:162

#### Returns

`void`

***

### inviteOnlyChecked

> **inviteOnlyChecked**: `boolean`

Defined in: src/types/Event/interface.ts:176

***

### isRegistered?

> `optional` **isRegistered**: `boolean`

Defined in: src/types/Event/interface.ts:164

***

### openEventDashboard()

> **openEventDashboard**: () => `void`

Defined in: src/types/Event/interface.ts:194

#### Returns

`void`

***

### publicChecked

> **publicChecked**: `boolean`

Defined in: src/types/Event/interface.ts:172

***

### recurrence

> **recurrence**: [`InterfaceRecurrenceRule`](../../../../utils/recurrenceUtils/recurrenceTypes/interfaces/InterfaceRecurrenceRule.md)

Defined in: src/types/Event/interface.ts:195

***

### registerableChecked

> **registerableChecked**: `boolean`

Defined in: src/types/Event/interface.ts:174

***

### registerEventHandler()

> **registerEventHandler**: () => `Promise`\<`void`\>

Defined in: src/types/Event/interface.ts:192

#### Returns

`Promise`\<`void`\>

***

### setAllDayChecked

> **setAllDayChecked**: `Dispatch`\<`SetStateAction`\<`boolean`\>\>

Defined in: src/types/Event/interface.ts:171

***

### setCustomRecurrenceModalIsOpen()?

> `optional` **setCustomRecurrenceModalIsOpen**: (`state`) => `void`

Defined in: src/types/Event/interface.ts:198

#### Parameters

##### state

`boolean` | (`prev`) => `boolean`

#### Returns

`void`

***

### setEventEndDate

> **setEventEndDate**: `Dispatch`\<`SetStateAction`\<`Date`\>\>

Defined in: src/types/Event/interface.ts:169

***

### setEventStartDate

> **setEventStartDate**: `Dispatch`\<`SetStateAction`\<`Date`\>\>

Defined in: src/types/Event/interface.ts:168

***

### setFormState()

> **setFormState**: (`state`) => `void`

Defined in: src/types/Event/interface.ts:185

#### Parameters

##### state

###### endTime

`string`

###### eventDescription

`string`

###### location

`string`

###### name

`string`

###### startTime

`string`

#### Returns

`void`

***

### setInviteOnlyChecked

> **setInviteOnlyChecked**: `Dispatch`\<`SetStateAction`\<`boolean`\>\>

Defined in: src/types/Event/interface.ts:177

***

### setPublicChecked

> **setPublicChecked**: `Dispatch`\<`SetStateAction`\<`boolean`\>\>

Defined in: src/types/Event/interface.ts:173

***

### setRecurrence

> **setRecurrence**: `Dispatch`\<`SetStateAction`\<[`InterfaceRecurrenceRule`](../../../../utils/recurrenceUtils/recurrenceTypes/interfaces/InterfaceRecurrenceRule.md)\>\>

Defined in: src/types/Event/interface.ts:196

***

### setRegisterableChecked

> **setRegisterableChecked**: `Dispatch`\<`SetStateAction`\<`boolean`\>\>

Defined in: src/types/Event/interface.ts:175

***

### toggleDeleteModal()

> **toggleDeleteModal**: () => `void`

Defined in: src/types/Event/interface.ts:163

#### Returns

`void`

***

### userId

> **userId**: `string`

Defined in: src/types/Event/interface.ts:165
