[Admin Docs](/)

***

# Interface: InterfaceCampaignModal

Defined in: src/screens/AdminPortal/OrganizationFundCampaign/modal/types.ts:14

Props interface for the CampaignModal component.

- isOpen: Controls visibility of the modal
- hide: Callback function to close the modal
- fundId: ID of the fund this campaign belongs to
- orgId: ID of the organization
- campaign: Existing campaign data for editing, or null for create mode
- refetchCampaign: Callback to refresh the campaign list after changes
- mode: Determines if the modal is in 'create' or 'edit' mode

## Properties

### campaign

> **campaign**: [`InterfaceCampaignInfo`](../../../../../../utils/interfaces/interfaces/InterfaceCampaignInfo.md)

Defined in: src/screens/AdminPortal/OrganizationFundCampaign/modal/types.ts:19

***

### fundId

> **fundId**: `string`

Defined in: src/screens/AdminPortal/OrganizationFundCampaign/modal/types.ts:17

***

### hide()

> **hide**: () => `void`

Defined in: src/screens/AdminPortal/OrganizationFundCampaign/modal/types.ts:16

#### Returns

`void`

***

### isOpen

> **isOpen**: `boolean`

Defined in: src/screens/AdminPortal/OrganizationFundCampaign/modal/types.ts:15

***

### mode

> **mode**: `"create"` \| `"edit"`

Defined in: src/screens/AdminPortal/OrganizationFundCampaign/modal/types.ts:21

***

### orgId

> **orgId**: `string`

Defined in: src/screens/AdminPortal/OrganizationFundCampaign/modal/types.ts:18

***

### refetchCampaign()

> **refetchCampaign**: () => `void`

Defined in: src/screens/AdminPortal/OrganizationFundCampaign/modal/types.ts:20

#### Returns

`void`
