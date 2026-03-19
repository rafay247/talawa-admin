[Admin Docs](/)

***

# Interface: InterfaceSortingButtonProps

Defined in: src/types/shared-components/SortingButton/interface.ts:14

Props for the SortingButton component.

## Properties

### ariaLabel?

> `optional` **ariaLabel**: `string`

Defined in: src/types/shared-components/SortingButton/interface.ts:34

Accessible label for the dropdown button (screen readers)

***

### buttonLabel?

> `optional` **buttonLabel**: `string`

Defined in: src/types/shared-components/SortingButton/interface.ts:30

Optional prop for custom button label

***

### className?

> `optional` **className**: `string`

Defined in: src/types/shared-components/SortingButton/interface.ts:28

Custom class name for the Dropdown

***

### containerClassName?

> `optional` **containerClassName**: `string`

Defined in: src/types/shared-components/SortingButton/interface.ts:38

Optional extra class for the dropdown container (e.g. from parent CSS module)

***

### dataTestIdPrefix

> **dataTestIdPrefix**: `string`

Defined in: src/types/shared-components/SortingButton/interface.ts:24

The prefix for data-testid attributes for testing

***

### dropdownTestId?

> `optional` **dropdownTestId**: `string`

Defined in: src/types/shared-components/SortingButton/interface.ts:26

The data-testid attribute for the Dropdown

***

### icon?

> `optional` **icon**: `string`

Defined in: src/types/shared-components/SortingButton/interface.ts:36

Optional custom icon to display in the button

***

### onSortChange()

> **onSortChange**: (`value`) => `void`

Defined in: src/types/shared-components/SortingButton/interface.ts:22

Callback function to handle sorting option change

#### Parameters

##### value

`string` | `number`

#### Returns

`void`

***

### selectedOption?

> `optional` **selectedOption**: `string` \| `number`

Defined in: src/types/shared-components/SortingButton/interface.ts:20

The currently selected sorting option

***

### sortingOptions

> **sortingOptions**: [`InterfaceSortingOption`](InterfaceSortingOption.md)[]

Defined in: src/types/shared-components/SortingButton/interface.ts:18

The list of sorting options to display in the Dropdown

***

### title?

> `optional` **title**: `string`

Defined in: src/types/shared-components/SortingButton/interface.ts:16

The title attribute for the Dropdown

***

### toggleClassName?

> `optional` **toggleClassName**: `string`

Defined in: src/types/shared-components/SortingButton/interface.ts:40

Optional extra class for the toggle button (e.g. from parent CSS module)

***

### type?

> `optional` **type**: `"filter"` \| `"sort"`

Defined in: src/types/shared-components/SortingButton/interface.ts:32

Type to determine the icon to display: 'sort' or 'filter'
