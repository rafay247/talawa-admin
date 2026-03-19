[Admin Docs](/)

***

# Interface: InterfaceLanguageSelectorProps

Defined in: src/types/UserPortal/UserPortalNavigationBar/interface.ts:173

Props interface for LanguageSelector subcomponent

Defines properties for the language selection dropdown that allows users
to switch between available interface languages (en, fr, hi, es, zh).

## Properties

### currentLanguageCode?

> `optional` **currentLanguageCode**: `string`

Defined in: src/types/UserPortal/UserPortalNavigationBar/interface.ts:197

Current selected language code

***

### dropDirection?

> `optional` **dropDirection**: `"start"` \| `"end"` \| `"up"` \| `"down"`

Defined in: src/types/UserPortal/UserPortalNavigationBar/interface.ts:187

Dropdown menu direction

***

### handleLanguageChange()

> **handleLanguageChange**: (`languageCode`) => `void` \| `Promise`\<`void`\>

Defined in: src/types/UserPortal/UserPortalNavigationBar/interface.ts:192

Handler called when a language is selected

#### Parameters

##### languageCode

`string`

#### Returns

`void` \| `Promise`\<`void`\>

***

### showLanguageSelector?

> `optional` **showLanguageSelector**: `boolean`

Defined in: src/types/UserPortal/UserPortalNavigationBar/interface.ts:177

Whether to display the language selector dropdown

***

### testIdPrefix?

> `optional` **testIdPrefix**: `string`

Defined in: src/types/UserPortal/UserPortalNavigationBar/interface.ts:182

Prefix for test IDs
