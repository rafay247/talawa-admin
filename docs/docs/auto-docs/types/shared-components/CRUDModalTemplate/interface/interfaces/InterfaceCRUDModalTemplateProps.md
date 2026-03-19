[Admin Docs](/)

***

# Interface: InterfaceCRUDModalTemplateProps

Defined in: src/types/shared-components/CRUDModalTemplate/interface.ts:92

Props for the base CRUDModalTemplate component

This is the foundation component that all specialized modal templates build upon.

## Extends

- [`InterfaceCrudModalBaseProps`](InterfaceCrudModalBaseProps.md)

## Properties

### centered?

> `optional` **centered**: `boolean`

Defined in: src/types/shared-components/CRUDModalTemplate/interface.ts:79

Whether to center the modal vertically on the page

#### Inherited from

[`InterfaceCrudModalBaseProps`](InterfaceCrudModalBaseProps.md).[`centered`](InterfaceCrudModalBaseProps.md#centered)

***

### children?

> `optional` **children**: `ReactNode`

Defined in: src/types/shared-components/CRUDModalTemplate/interface.ts:96

Content to render inside the modal body

***

### className?

> `optional` **className**: `string`

Defined in: src/types/shared-components/CRUDModalTemplate/interface.ts:73

Additional CSS class name for the modal

#### Inherited from

[`InterfaceCrudModalBaseProps`](InterfaceCrudModalBaseProps.md).[`className`](InterfaceCrudModalBaseProps.md#classname)

***

### customFooter?

> `optional` **customFooter**: `ReactNode`

Defined in: src/types/shared-components/CRUDModalTemplate/interface.ts:127

Custom footer content to replace the default action buttons
When provided, primaryText, secondaryText, and onPrimary are ignored

***

### data-testid?

> `optional` **data-testid**: `string`

Defined in: src/types/shared-components/CRUDModalTemplate/interface.ts:84

Test ID for the modal container (useful for testing)

#### Inherited from

[`InterfaceCrudModalBaseProps`](InterfaceCrudModalBaseProps.md).[`data-testid`](InterfaceCrudModalBaseProps.md#data-testid)

***

### error?

> `optional` **error**: `string`

Defined in: src/types/shared-components/CRUDModalTemplate/interface.ts:62

Error message to display in the modal body
When provided, shows an Alert component with the error

#### Inherited from

[`InterfaceCrudModalBaseProps`](InterfaceCrudModalBaseProps.md).[`error`](InterfaceCrudModalBaseProps.md#error)

***

### hideSecondary?

> `optional` **hideSecondary**: `boolean`

Defined in: src/types/shared-components/CRUDModalTemplate/interface.ts:121

Whether to hide the secondary (cancel) button

***

### loading?

> `optional` **loading**: `boolean`

Defined in: src/types/shared-components/CRUDModalTemplate/interface.ts:56

Indicates whether an async operation is in progress
When true, displays a loading spinner and disables action buttons

#### Inherited from

[`InterfaceCrudModalBaseProps`](InterfaceCrudModalBaseProps.md).[`loading`](InterfaceCrudModalBaseProps.md#loading)

***

### onClose()

> **onClose**: () => `void`

Defined in: src/types/shared-components/CRUDModalTemplate/interface.ts:37

Callback function invoked when the modal is closed
Triggered by close button, backdrop click, or Escape key

#### Returns

`void`

#### Inherited from

[`InterfaceCrudModalBaseProps`](InterfaceCrudModalBaseProps.md).[`onClose`](InterfaceCrudModalBaseProps.md#onclose)

***

### onPrimary()?

> `optional` **onPrimary**: () => `void`

Defined in: src/types/shared-components/CRUDModalTemplate/interface.ts:102

Callback function for the primary action button
If not provided, the primary button will not be rendered

#### Returns

`void`

***

### open?

> `optional` **open**: `boolean`

Defined in: src/types/shared-components/CRUDModalTemplate/interface.ts:26

Controls whether the modal is visible (defaults to false)

#### Inherited from

[`InterfaceCrudModalBaseProps`](InterfaceCrudModalBaseProps.md).[`open`](InterfaceCrudModalBaseProps.md#open)

***

### primaryDisabled?

> `optional` **primaryDisabled**: `boolean`

Defined in: src/types/shared-components/CRUDModalTemplate/interface.ts:115

Whether to disable the primary button
Automatically disabled when loading is true

***

### primaryText?

> `optional` **primaryText**: `string`

Defined in: src/types/shared-components/CRUDModalTemplate/interface.ts:43

Text for the primary action button

#### Inherited from

[`InterfaceCrudModalBaseProps`](InterfaceCrudModalBaseProps.md).[`primaryText`](InterfaceCrudModalBaseProps.md#primarytext)

***

### primaryVariant?

> `optional` **primaryVariant**: `"primary"` \| `"success"` \| `"danger"`

Defined in: src/types/shared-components/CRUDModalTemplate/interface.ts:108

Variant style for the primary button

***

### secondaryText?

> `optional` **secondaryText**: `string`

Defined in: src/types/shared-components/CRUDModalTemplate/interface.ts:49

Text for the secondary action button

#### Inherited from

[`InterfaceCrudModalBaseProps`](InterfaceCrudModalBaseProps.md).[`secondaryText`](InterfaceCrudModalBaseProps.md#secondarytext)

***

### showFooter?

> `optional` **showFooter**: `boolean`

Defined in: src/types/shared-components/CRUDModalTemplate/interface.ts:133

Whether to show the modal footer at all

***

### size?

> `optional` **size**: [`ModalSize`](../type-aliases/ModalSize.md)

Defined in: src/types/shared-components/CRUDModalTemplate/interface.ts:68

Modal size variant

#### Inherited from

[`InterfaceCrudModalBaseProps`](InterfaceCrudModalBaseProps.md).[`size`](InterfaceCrudModalBaseProps.md#size)

***

### title

> **title**: `string`

Defined in: src/types/shared-components/CRUDModalTemplate/interface.ts:31

Modal title displayed in the header

#### Inherited from

[`InterfaceCrudModalBaseProps`](InterfaceCrudModalBaseProps.md).[`title`](InterfaceCrudModalBaseProps.md#title)
