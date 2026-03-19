[Admin Docs](/)

***

# Interface: InterfaceAgendaDragAndDropProps

Defined in: src/types/AdminPortal/Agenda/interface.ts:295

Props for the AgendaDragAndDrop component.

Defines the data and callback handlers required to render
agenda folders and agenda items with drag-and-drop support,
along with edit, preview, and delete actions.

## Properties

### agendaFolderConnection

> **agendaFolderConnection**: `"Organization"` \| `"Event"`

Defined in: src/types/AdminPortal/Agenda/interface.ts:298

***

### folders

> **folders**: [`InterfaceAgendaFolderInfo`](InterfaceAgendaFolderInfo.md)[]

Defined in: src/types/AdminPortal/Agenda/interface.ts:296

***

### onDeleteFolder()

> **onDeleteFolder**: (`folder`) => `void`

Defined in: src/types/AdminPortal/Agenda/interface.ts:302

#### Parameters

##### folder

[`InterfaceAgendaFolderInfo`](InterfaceAgendaFolderInfo.md)

#### Returns

`void`

***

### onDeleteItem()

> **onDeleteItem**: (`item`) => `void`

Defined in: src/types/AdminPortal/Agenda/interface.ts:306

#### Parameters

##### item

[`InterfaceAgendaItemInfo`](InterfaceAgendaItemInfo.md)

#### Returns

`void`

***

### onEditFolder()

> **onEditFolder**: (`folder`) => `void`

Defined in: src/types/AdminPortal/Agenda/interface.ts:301

#### Parameters

##### folder

[`InterfaceAgendaFolderInfo`](InterfaceAgendaFolderInfo.md)

#### Returns

`void`

***

### onEditItem()

> **onEditItem**: (`item`) => `void`

Defined in: src/types/AdminPortal/Agenda/interface.ts:305

#### Parameters

##### item

[`InterfaceAgendaItemInfo`](InterfaceAgendaItemInfo.md)

#### Returns

`void`

***

### onPreviewItem()

> **onPreviewItem**: (`item`) => `void`

Defined in: src/types/AdminPortal/Agenda/interface.ts:304

#### Parameters

##### item

[`InterfaceAgendaItemInfo`](InterfaceAgendaItemInfo.md)

#### Returns

`void`

***

### refetchAgendaFolder()

> **refetchAgendaFolder**: () => `void`

Defined in: src/types/AdminPortal/Agenda/interface.ts:307

#### Returns

`void`

***

### setFolders

> **setFolders**: `Dispatch`\<`SetStateAction`\<[`InterfaceAgendaFolderInfo`](InterfaceAgendaFolderInfo.md)[]\>\>

Defined in: src/types/AdminPortal/Agenda/interface.ts:297

***

### t()

> **t**: (`key`) => `string`

Defined in: src/types/AdminPortal/Agenda/interface.ts:299

#### Parameters

##### key

`string`

#### Returns

`string`
