[Admin Docs](/)

***

# Interface: InterfacePledgeModal

Defined in: src/screens/UserPortal/Campaigns/PledgeModal.tsx:26

Props for the `PledgeModal` component.

## Properties

### campaignId

> **campaignId**: `string`

Defined in: src/screens/UserPortal/Campaigns/PledgeModal.tsx:32

ID of the campaign associated with the pledge.

***

### hide()

> **hide**: () => `void`

Defined in: src/screens/UserPortal/Campaigns/PledgeModal.tsx:30

Handler to close the modal.

#### Returns

`void`

***

### isOpen

> **isOpen**: `boolean`

Defined in: src/screens/UserPortal/Campaigns/PledgeModal.tsx:28

Indicates whether the modal is open or closed.

***

### mode

> **mode**: `"create"` \| `"edit"`

Defined in: src/screens/UserPortal/Campaigns/PledgeModal.tsx:40

Determines whether the modal is in create or edit mode.

***

### pledge

> **pledge**: [`InterfacePledgeInfo`](../../../../../utils/interfaces/interfaces/InterfacePledgeInfo.md)

Defined in: src/screens/UserPortal/Campaigns/PledgeModal.tsx:36

Pledge data to edit; null when creating a new pledge.

***

### refetchPledge()

> **refetchPledge**: () => `void`

Defined in: src/screens/UserPortal/Campaigns/PledgeModal.tsx:38

Trigger to refetch pledge data after updates.

#### Returns

`void`

***

### userId

> **userId**: `string`

Defined in: src/screens/UserPortal/Campaigns/PledgeModal.tsx:34

ID of the user creating or editing the pledge.
