WIP
## **Code Styling Rules**
* All Constants and Statics at the top of the class using PascalCase
```C#
public const float SomeConstant = 1f;

public static float SomeStatic;
```

# Class order: 
1.  Constant Fields
2.  Statics (In the same order as below)
3.  Fields with Attributes (In the same order as below)
4.  Public Fields
5.  Protected Fields
6.  Private Fields 
7.  Events
8.  One Line Properties
9.  Properties
10. Unity Methods,
11. Public Methods
12. Protected Methods 
13. Private Methods
14. Event Methods
15. Editor Methods

Example:
```C#
using System;
using UnityEngine;
 
namespace SV.AIBIMS.Example
{
    public class Example1 : MonoBehaviour
    {
        public const string PoolName = "Pool";
        
        [SerializeField]
        private Rigidbody rigidbody;
 
        [SerializeField]
        private Component component;
 
        [SerializeField]
        private float stoppingDistance;
       
        private Enemy target;
        private Data data;
       
        public event Action OnDamageTaken;
 
        public int MaxHp => date.MaxHp;
 
        public int CurrentHp
        {
            get
            {
                return data.CurrentHp;
            }
            set
            {
                data.CurrentHp = Mathf.Clamp(data.CurrentHp - value, 0, MaxHp);
            }
        }
       
        #region Unity Method
 
        private void Awake()
        {
            // Do something
        }
 
        private void Start()
        {
            SomeStaticManager.OnEvent += OnEventMethod;
        }
 
        private void OnDestroy()
        {
            SomeStaticManager.OnEvent -= OnEventMethod;
        }
 
        #endregion Unity Method
 
        public void Attack()
        {
            if (target == null)
            {
                return;
            }
           
            //Do something
        }

       public void OnEventMethod(EventArgs args)
       {

       }

#if UNITY_EDITOR
       public void OnGizmo()
       {

       }
       
       // Editor helper method
#endif
    }
}

```
* Use the past tense when naming delegates, “OnChanged” instead of “OnChange”.
* Always add braces ‘{ }’ even if it's a one-line null check.
* Do not use gameObject.AddComponent at runtime.
* Don’t hardcode values.
* Don’t use _snakeCase for Fields.
* Add summaries to Public Methods
* No more than 4 arguments per method.
* Use SV.AIBIMS namespace

# Curly Brace Style Rule

Do not inline opening braces, while this can save lines, it can lead to confusion because having curly braces everywhere can make the code look really messy.

```C#
class Example
{
    void DoSomething()
    {
        if (condition)
        {
          // ...
        }
        else
        {
          // ...
        }
    }
}
```
# Examples
**Avoid**</br>
```C#
public class Example
{
   private int someInt;
   public float someFloat;

   public const int Constant;

   [Serializafield]
   private RigiBody rb;

}
```
**Use**<br>
```C#
public class Example
{
   public const int Constant

   [Serializefield]
   private RigidBody rb;

   public float someFloat;

   private int someInt;
}
```

**Avoid**
```c#
[Serializefield, BoxGroup("Info")] public RigidBody rg;
```
**Use**
```c#
[Serializefield, BoxGroup("Info")] 
public RigidBody rg;
```

# Use Guards where possible

* This technique is better for the CPU.
* It prevents unnecessary indentation.
* It encourages error handling.

**Avoid**
```c#
if (value != null)
{
  //Do something
}
```

**Use**
```c#
if (value == null)
{
    return;
}

//Do something
```

# Do not fragment Editor Methods/Properties

Keep editor methods and variable declarations together as much as possible.

**Avoid**
```C#
#if Unity_Editor
Method1();
#endif
Method2();
Method2();

#if Unity_Editor
Method3();
#endif
```

**Use**
```C#
#if Unity_Editor
Method1();
Method3();
#endif

Method2();
Method2();

```
** Note: If you have to place a lot of methods into the Unity_Editor #if directive, it would be a better idea to create a partial class, so if you have SomeClass, you'd make a partial called SomeClassEditor and move your editor methods there. **

# Avoid one-liner if statements

Always add braces to if statements, because if you run into a situation where you need to add more code to the if statement, you won't waste time having to add them back.

**Avoid**
```C#
if(check_condition)
   one Line instruction
```

**Use**
```C#
if(check_condition)
{
   one Line instruction
}
```

Adding braces to if statements can also prevent unfortunate scenarios like this:
```C#
static void Main(string[] args)
{
    int a = 1, b = 2, c = 3;           
 
    if (a == 2)     // Statement false, should not execute following lines           
        b = b + 1;  // Not executing this line
        c = 5;      // But executing this line, which is wrong, not considering part of if condition       
             
    Console.WriteLine("b: " + b.ToString());
    Console.WriteLine("c: " + c.ToString());

    Console.ReadLine();
}
```

**Avoid**
```C#
private void Method4(){}
private void Method2(){}

private void Method1()
{
Method2()
Method3()
}
private void Method3(){}
```

**Use**
```C#
private void Method1()
{
Method2()
Method3()
Method4()
}
private void Method2(){}
private void Method3(){}
private void Method4(){}
```

# Wrap long method chains

**Avoid**
```C#
value.Method1().Method2().Method3().Method4()
```

**Use**
```C#
value.Method1()
     .Method2()
     .Method3()
     .Method4();
```

# Always add the I Prefix to Interfaces

**Avoid**
```C#
interface DoAmazingThings
```

**Use**
```C#
interface IDoAmazingThings
```

# Always unsubscribe event methods

Make sure to unsubscribe event methods or they will continuously get called even if the original object that subscribed to the event has been destroyed.

**Avoid**
```C#
private void Start()
{
    SomeStaticManager.SomeEvent += OnSomeEvent;
}

private void OnSomeEvent(EventArgs args)
{
    // Do Something
}
```

**Use**
```C#
private void Start()
{
    SomeStaticManager.SomeEvent += OnSomeEvent;
}

private void OnDestroy()
{
    SomeStaticManager.SomeEvent -= OnSomeEvent;
}

private void OnSomeEvent(EventArgs args)
{
    // Do Something
}
```

# Tips

# Be careful about invoking events

If an exception is thrown during an event invocation, the invocation of the event will stop completely, be mindful of this in critical scenarios where code must execute or the program will be in an unhandled state.

**Avoid**
```C#
private void SomeImportantMethod()
{
    SomeStaticManager.OnEvent += OnEvent;

    // This will never get called.
    SomeImportantMethod();
}

private void OnEvent()
{
    throw new System.NotImplementedException();
}

private void SomeImportantMethod()
{
    // Do really really important things.
}
```

**Solution Example**
There are many ways to get around this, this is an example.
```C#
private void SomeImportantMethod()
{
    try
    {
        SomeStaticManager.OnEvent += OnEvent;
    }
    finally
    {
        // This will get called even if there is an exception
        SomeImportantMethod();
    }
}

private void OnEvent()
{
    throw new System.NotImplementedException();
}

private void SomeImportantMethod()
{
    // Do really really important things.
}
```
