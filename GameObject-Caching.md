# GameObject Caching 

***

## Local GameObject Cache
For game objects that need frequent access from many scripts, it is often easiest to store a reference to them in easy-to-access locations. If a scene may have many objects of the same type, one should store a reference to the object in locally within the class that needs it. Using the **_SerializeField_** attribute will then allow the GameObject to be assigned manually within the inspector. 

Example:
```c#
public class TestClass : MonoBehavior
{
    [SerializeField]
    TestController testController;
    // Class Code Following...
}
```

## Global GameObject Cache
However, there are also many objects in which only one exists in the scene, but many items use it. There are 2 models for storing these.
