# Naming Conventions
All variables and functions should be given a meaningful name with no less than 3 characters. 

Naming conventions by type.

## Classes and Structs
**Identifier Type** | **Style**
---|---
Name | CamelCase
Public Properties | CamelCase
Private Properties | _CamelCase
Public Fields | camelCase
Private Fields | _camelCase
Public Functions | CamelCase
Private Functions | CamelCase

Static values follow the same convention as their non-static counterparts. Static fields, properties, and functions should be at the very top of the class.

## Enums
**Identifier Type** | **Style**
---|---
Name | CamelCase
Values | SNAKE_CASE

***

# Comments
## Classes and Structs
```
/// <summary>
/// A general overview of the class and what it is used for
/// </summary>
```

## Functions
``` C#
/// <summary>
/// A short summary of what the function does
/// </summary>
/// <param name="parameter name">What the parameter is for</param> - If not parameters, leaver blank
/// <returns> describe the return value </returns>
```