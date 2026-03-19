[Admin Docs](/)

***

# Interface: InterfaceUseFormModalReturn\<T\>

Defined in: src/types/shared-components/CRUDModalTemplate/interface.ts:321

Return type for useFormModal hook

## Extends

- [`InterfaceUseModalStateReturn`](InterfaceUseModalStateReturn.md)

## Extended by

- [`InterfaceUseMutationModalReturn`](InterfaceUseMutationModalReturn.md)

## Type Parameters

### T

`T`

## Properties

### close()

> **close**: () => `void`

Defined in: src/types/shared-components/CRUDModalTemplate/interface.ts:313

Closes the modal

#### Returns

`void`

#### Inherited from

[`InterfaceUseModalStateReturn`](InterfaceUseModalStateReturn.md).[`close`](InterfaceUseModalStateReturn.md#close)

***

### formData

> **formData**: `T`

Defined in: src/types/shared-components/CRUDModalTemplate/interface.ts:325

Form data being edited

***

### isOpen

> **isOpen**: `boolean`

Defined in: src/types/shared-components/CRUDModalTemplate/interface.ts:309

Whether the modal is currently open

#### Inherited from

[`InterfaceUseModalStateReturn`](InterfaceUseModalStateReturn.md).[`isOpen`](InterfaceUseModalStateReturn.md#isopen)

***

### isSubmitting

> **isSubmitting**: `boolean`

Defined in: src/types/shared-components/CRUDModalTemplate/interface.ts:331

Whether the form is currently submitting

***

### open()

> **open**: () => `void`

Defined in: src/types/shared-components/CRUDModalTemplate/interface.ts:311

Opens the modal

#### Returns

`void`

#### Inherited from

[`InterfaceUseModalStateReturn`](InterfaceUseModalStateReturn.md).[`open`](InterfaceUseModalStateReturn.md#open)

***

### openWithData()

> **openWithData**: (`data`) => `void`

Defined in: src/types/shared-components/CRUDModalTemplate/interface.ts:327

Sets the form data and opens the modal

#### Parameters

##### data

`T`

#### Returns

`void`

***

### reset()

> **reset**: () => `void`

Defined in: src/types/shared-components/CRUDModalTemplate/interface.ts:329

Resets form data and closes the modal

#### Returns

`void`

***

### setIsSubmitting()

> **setIsSubmitting**: (`value`) => `void`

Defined in: src/types/shared-components/CRUDModalTemplate/interface.ts:333

Sets the submitting state

#### Parameters

##### value

`boolean`

#### Returns

`void`

***

### toggle()

> **toggle**: () => `void`

Defined in: src/types/shared-components/CRUDModalTemplate/interface.ts:315

Toggles the modal open/close state

#### Returns

`void`

#### Inherited from

[`InterfaceUseModalStateReturn`](InterfaceUseModalStateReturn.md).[`toggle`](InterfaceUseModalStateReturn.md#toggle)
