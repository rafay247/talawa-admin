[Admin Docs](/)

***

# Type Alias: UserProfileMenuItem

> **UserProfileMenuItem** = `object`

Defined in: src/types/UserPortal/UserPortalNavigationBar/types.ts:26

User profile menu item configuration

## Properties

### icon?

> `optional` **icon**: `React.ComponentType`\<\{ `className?`: `string`; \}\>

Defined in: src/types/UserPortal/UserPortalNavigationBar/types.ts:46

Icon component (optional)

***

### id

> **id**: `string`

Defined in: src/types/UserPortal/UserPortalNavigationBar/types.ts:30

Unique identifier

***

### isDivider?

> `optional` **isDivider**: `boolean`

Defined in: src/types/UserPortal/UserPortalNavigationBar/types.ts:56

Whether this is a divider item (renders as Dropdown.Divider)

***

### label

> **label**: `string`

Defined in: src/types/UserPortal/UserPortalNavigationBar/types.ts:35

Display label or translation key

***

### onClick()

> **onClick**: () => `void` \| `Promise`\<`void`\>

Defined in: src/types/UserPortal/UserPortalNavigationBar/types.ts:51

Click handler

#### Returns

`void` \| `Promise`\<`void`\>

***

### testId?

> `optional` **testId**: `string`

Defined in: src/types/UserPortal/UserPortalNavigationBar/types.ts:61

Test ID for testing

***

### translationKey?

> `optional` **translationKey**: `string`

Defined in: src/types/UserPortal/UserPortalNavigationBar/types.ts:41

Translation key prefix (optional)

#### Default Value

```ts
'common'
```
