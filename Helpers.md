There are many helper methods in Xposed that can make developing a module much easier.

# Class `XposedHelpers`
I recommend adding this class to the Eclipse favorites for static imports: Window => Preferences => Java => Editor => Content Assist => Favorites => New Type, enter de.robv.android.xposed.XposedHelpers. By doing this, Eclipse will automatically suggest the methods from this class if you start typing "get.." for example and will create a static import of that method (that means you don't have the classname visible in your code).

## findMethod / findConstructor / findField
There are a couple of methods for retrieving methods, constructors and fields without using reflection yourself. Also, you can find methods and constructors using a "best match" for certain parameter types. So for example, you can call `findMethodBestMatch(Class<?> clazz, String methodName, Object... args)` with a `TextView` argument and it will also find a method with the given name that takes a `View` parameter if no more specific variant exists.

## callMethod / callStaticMethod / newInstance
Making use of the findXXX methods mentioned above, these methods make it easy to call a method or create a new instance of a class. The caller doesn't have to use reflection for this. There is no need to retrieve the method before, just use these methods to call it on-the-fly. The types of the parameters are automatically copied from the actual parameter values and the best-matching method is called.
In case you want to explicitly specify the type for a parameter, create a `Class<?>` array and pass it to callXXX/newInstance. You can leave some of the items in the array empty (`null`) to use the class of the actual parameter, but the array length has to match the number of parameters.

## getXXXField / setXXXField / getStaticXXXField /setStaticXXXField
These are wrappers to easily get and set the content of instance and class variables. You just need the reference to the object, the field name and type (and the new value for setters of course). If you want to get/set a static field and don't have an object reference, you can use the `getStaticXXX` and `setStaticXXX` methods. There is however no need to differentiate between static and instance fields when you have an object reference, the `getXXX` and `setXXX` can set both.