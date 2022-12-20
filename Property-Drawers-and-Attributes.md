# Property Drawers and Attributes
## Button
**Property Drawer Name:** ButtonDrawer

**Attribute Name:** ButtonAttribute

**Description:** Creates a button in the inspector for class methods

**Usage:**
```csharp
[Button(nameof(foo))]   //place Button Attribute on bool 
[SerializeField]        //Ensures the button is seen in the inspector
bool button_foo;        //for convention, put “button_” followed by the function name 
public void foo(){...}
```

***


## Disable On Play
**Property Drawer Name:** DisableOnPlayPropertyDrawer

**Attribute Name:** DisableOnPlayAttribute

**Description: **Disables or hides a variable in the inspector when the game is playing

**Usage:**

**For Disable:**
```csharp
[DisableOnPlay]
public int health;
```
OR

```csharp
[DisableOnPlay(false)]
public int health;
```

**For Hide:**
```csharp
[DisableOnPlay(true)]
public int health;
```

***

## Disable
**Property Drawer Name:** DisablePropertyDrawer

**Attribute Name:** DisableAttribute

**Description:** Disables variables in the inspector

**Usage:**

```csharp
`[Disable]`
`public int health;`
```
