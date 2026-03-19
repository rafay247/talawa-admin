[Admin Docs](/)

***

# Function: sanitizeInput()

> **sanitizeInput**(`input`): `string`

Defined in: src/utils/SanitizeInput.tsx:8

Sanitizes user input to prevent XSS attacks
Uses multiple passes and stricter pattern matching

## Parameters

### input

`string`

The string to sanitize

## Returns

`string`

The sanitized string with dangerous content removed
