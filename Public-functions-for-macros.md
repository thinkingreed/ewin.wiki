- [Edit](#edit)
  - [insertString](#insertstring)
- [GetString](#getstring)
  - [getSelectedString](#getselectedstring)
  - [getAllString](#getallstring)
- [Search](#search)
  - [searchAll](#searchall)


# Edit
## insertString
**<code>function insertString(insStr): void</code>**

Inserts a string at the cursor position in the editor.

| Param  | Type                | Description  |
| ------ | ------------------- | ------------ |
| insStr | <code>string</code> | Insert string|

# GetString

## getSelectedString
**<code>function getSelectedString(): string</code>**

Gets the character string selected in the editor.

| returns| Type                | Description  |
| ------ | ------------------- | ------------ |
|   ―    | <code>string</code> | Selected string|

* If the string is not selected, the empty string "" will be acquired.
  
## getAllString
**<code>function getAllString(): string</code>**

Gets all the strings in the editor.

| returns| Type                | Description  |
| ------ | ------------------- | ------------ |
|   ―    | <code>string</code> | All string   |

* If the string does not exist, the empty string "" is retrieved.

# Search

## searchAll
**<code>function searchAll(searchStr, searchConditions): void</code>**

Searches for all character strings under the specified conditions.

| Param            | Type                | Description         |
| ------           | ------------------- | ------------        |
| searchStr        | <code>string</code> | Search string       |
| searchConditions | <code>object</code> | Search conditions   |

Search conditions(Default configuration)
```json
{
    caseSens: true,
    regex: false,
}
```
caseSens(bool):Case sensitive:bool 

regex(bool):Regex 

* If omitted, the default value of the type is used.
