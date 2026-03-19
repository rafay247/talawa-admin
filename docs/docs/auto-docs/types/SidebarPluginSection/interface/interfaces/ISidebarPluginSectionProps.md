[Admin Docs](/)

***

# Interface: ISidebarPluginSectionProps

Defined in: src/types/SidebarPluginSection/interface.ts:6

Interface for SidebarPluginSection component props.

## Properties

### hideDrawer

> **hideDrawer**: `boolean`

Defined in: src/types/SidebarPluginSection/interface.ts:10

Whether the drawer is hidden/collapsed

***

### onItemClick()?

> `optional` **onItemClick**: () => `void`

Defined in: src/types/SidebarPluginSection/interface.ts:14

(Optional) Handler for plugin item clicks

#### Returns

`void`

***

### orgId?

> `optional` **orgId**: `string`

Defined in: src/types/SidebarPluginSection/interface.ts:12

(Optional) Organization ID for org-specific plugins

***

### pluginItems

> **pluginItems**: [`IDrawerExtension`](../../../../plugin/types/interfaces/IDrawerExtension.md)[]

Defined in: src/types/SidebarPluginSection/interface.ts:8

Array of plugin drawer items

***

### useSimpleButton?

> `optional` **useSimpleButton**: `boolean`

Defined in: src/types/SidebarPluginSection/interface.ts:16

(Optional) Use simple button style (for org drawers)
