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
#### hint: typing '///' above any function, class, variable... will automatically fill out the comment block for you leaving only the summaries
## Classes and Structs
``` C#
/// <summary>
/// A general overview of the class and what it is used for
/// </summary>
```

## Functions
``` C#
/// <summary>
/// A short summary of what the function does
/// </summary>
/// <param name="parameter name">What the parameter is for</param> - If no parameters, remove this line
/// <returns> describe the return value </returns> - If function is void, remove this line
```

## Fields and Properties
``` C#
// a simple description of the variables use
```

## Header Blocks
At the top of every file there should be a comment block with the following
``` C#
// File Name
// Author(s)
// In partial completion of the SPU Software Engineering Course Sequence (CSC4151 and CSC4152)
// Atrius Games
```

## Other
If any block of code is confusing or not self-explanatory, it should be given comments to describe its purpose. If at any point a team member reads a block of code and does not understand it, they should reach out to the author for help.

***

# Misc
* File names and class names must match
* Global variables are not allowed
* Static variables and functions should be avoided, except in a controller class
* All input should be received through the input manager *Not yet implemented, but should be marked if found*
* classes should avoid directly modifying variables in other classes, except when a child of a controller
* coroutines and async functions should be isolated and should ensure proper thread safety
* Use the Helper classes when possible, to make the inspector more manageable
* Variables that cannot be changed during play should be hidden or locked using the helper property drawer classes
* Getter and Setter functions should be created using properties instead of functions where possible

