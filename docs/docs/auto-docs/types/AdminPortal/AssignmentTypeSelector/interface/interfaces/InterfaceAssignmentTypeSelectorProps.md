[Admin Docs](/)

***

# Interface: InterfaceAssignmentTypeSelectorProps

Defined in: src/types/AdminPortal/AssignmentTypeSelector/interface.ts:9

Props interface for the AssignmentTypeSelector component.

## Properties

### assignmentType

> **assignmentType**: [`AssignmentType`](../type-aliases/AssignmentType.md)

Defined in: src/types/AdminPortal/AssignmentTypeSelector/interface.ts:11

Current assignment type selection

***

### isVolunteerDisabled

> **isVolunteerDisabled**: `boolean`

Defined in: src/types/AdminPortal/AssignmentTypeSelector/interface.ts:15

Whether the volunteer chip is disabled

***

### isVolunteerGroupDisabled

> **isVolunteerGroupDisabled**: `boolean`

Defined in: src/types/AdminPortal/AssignmentTypeSelector/interface.ts:17

Whether the volunteer group chip is disabled

***

### onClearVolunteer()

> **onClearVolunteer**: () => `void`

Defined in: src/types/AdminPortal/AssignmentTypeSelector/interface.ts:19

Callback to clear volunteer selection when switching to volunteer group

#### Returns

`void`

***

### onClearVolunteerGroup()

> **onClearVolunteerGroup**: () => `void`

Defined in: src/types/AdminPortal/AssignmentTypeSelector/interface.ts:21

Callback to clear volunteer group selection when switching to volunteer

#### Returns

`void`

***

### onTypeChange()

> **onTypeChange**: (`type`) => `void`

Defined in: src/types/AdminPortal/AssignmentTypeSelector/interface.ts:13

Callback fired when assignment type changes

#### Parameters

##### type

[`AssignmentType`](../type-aliases/AssignmentType.md)

#### Returns

`void`
