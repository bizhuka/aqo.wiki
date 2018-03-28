Local structures better suits for 1 program, if you want to make options available in several areas you can define global structure or define it in global class itself, but there is more convenient way to store the options in the attributes of the class. This way is more OOP like.
In that case the options can be created simply by pressing F8

![](img/02_F8.png)

To create new option based on class attributes just make copy of ZCL_AQO_OPT_EXAMPLE class (like the extension FM in the search helps).
The main reason why it is worth doing so, is that there are a few nuances in the class

First of all, mark desired fields as `Public` and `READ-ONLY` (Since options usually do not change at runtime by definition)

![](img/02_attr.png)


You can also use static attributes for options, but not mix instance and static attributes in the same class

And because attributes marked as READ-ONLY are not available for changing outside of the host class, we have to specify class as a friend to the ZCL_AQO

![](img/02_friend.png)


* To avoid creating multiple instances of the class (the options should exist in instance), it is marked as `CREATE PRIVATE` and that’s why a single static get_instance method is created. 

To access **instance** values, you should use construction like this
```abap
` ZCL_AQO_OPT_EXAMPLE( )=>GET_INSTANCE( )->BUKRS_RANGE` (or use public methods instead)
```

For reading **static** values you can use CLASS_CONSTRUCTOR without additional methods.

Another benefit of using class attributes that you can initialize values directly in definition

![](img/02_init.png)

In editor it will look like

![](img/02_new.png)

![](img/02_old.png)
 
