# GameObject Caching 

***

## Local GameObject Cache
For game objects that need frequent access from within a single script, it is often easiest to store a reference to them in easy-to-access locations. If a scene may have many objects of the same type, one should store a reference to the object locally within the class that needs it. Using the **_SerializeField_** attribute will then allow the GameObject to be assigned manually within the inspector. 

Example:
```c#
public class TestClass : MonoBehavior
{
    [SerializeField]
    TestController testController;
    // Class Code Following...
}
```

## Global GameObject Caches
There are also many GameObjects that may need frequent access from a large number of scripts. If there are many instances of the GameObject, it is often easiest to use local Caching. However, When there is only a single copy of the GameObject in a scene (For example, Game Controllers), it is best to store a global reference to the object. 

There are generally 2 models for doing this: **Static Caching** and **GameController Caching**. 

### GameController Caching
This is how most Controller and Manager objects should be cached. Rather than creating a true static reference, put the reference inside of the GameController class or one of its children. By doing this, you should only ever have to use one static reference in your top-level GameController. Since there is only one object of this type in the scene, it is easiest to simply instantiate these objects on first use by grabbing that scene object 

Example:
```c#
public class GameController
{
    public TestController TestController{
        get
        {
            if(testController == null)
            {
                testController = GameObject.FindObjectOfType<TestController>();
            {
            return testController;
        }
    }
    private TestController testController;
}
```

### Static Caching
_This should only be used in absolutely necessary situations_
The other way to make an object global is to statically cache a reference to the object as a static variable in the class itself. Then the object can be accessed from any script by calling on the static variable. This should be used sparingly, since the GameController should handle managing static references in most situations.

Example:
```c#
public class TestController
{
    public static TestController Main{
        get
        {
            if(main == null)
            {
                main = GameObject.FindObjectOfType<TestController>();
            {
            return main;
        }
    }
    private TestController main;
}
```