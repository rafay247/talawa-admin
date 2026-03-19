[Admin Docs](/)

***

# Interface: InterfaceUserPortalCardProps

Defined in: src/types/UserPortal/UserPortalCard/interface.ts:12

Props for UserPortalCard — a flexible layout wrapper for User Portal cards.

Layout:
[ imageSlot ] [ children / content ] [ actionsSlot ]

This component centralizes layout, spacing, and density while keeping
all content and text controlled by consuming components.

## Properties

### actionsSlot?

> `optional` **actionsSlot**: `ReactNode`

Defined in: src/types/UserPortal/UserPortalCard/interface.ts:18

(Optional) Right section (buttons, badges, counters)

***

### ariaLabel?

> `optional` **ariaLabel**: `string`

Defined in: src/types/UserPortal/UserPortalCard/interface.ts:26

(Optional) Accessible label for the card container (i18n required)

***

### children

> **children**: `ReactNode`

Defined in: src/types/UserPortal/UserPortalCard/interface.ts:16

Main content area (required)

***

### className?

> `optional` **className**: `string`

Defined in: src/types/UserPortal/UserPortalCard/interface.ts:22

(Optional) Additional class for the outer container

***

### dataTestId?

> `optional` **dataTestId**: `string`

Defined in: src/types/UserPortal/UserPortalCard/interface.ts:24

(Optional) Test id prefix for unit/e2e testing

***

### imageSlot?

> `optional` **imageSlot**: `ReactNode`

Defined in: src/types/UserPortal/UserPortalCard/interface.ts:14

(Optional) Left section (avatar, logo, thumbnail, icon)

***

### variant?

> `optional` **variant**: `"compact"` \| `"standard"` \| `"expanded"`

Defined in: src/types/UserPortal/UserPortalCard/interface.ts:20

Visual density preset controlling padding and spacing
