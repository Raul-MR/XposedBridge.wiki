Alright.. you want to learn how you can create a new module for Xposed? Then read this tutorial (or let's rather call it "extensive essay") and learn how to approach this. This includes not only the technical "create this file and insert ...", but also the thinking behind it, which is the step where value is created and for which you really need to understand what you do and why. If you feel like "TL;DR", you can just look at the final source code and read the "[Making the project an Xposed module](#definingmodules)" chapter. But you will get a better understanding if you read the whole tutorial. You will save the time spent for reading this later because you don't have to figure everything out yourself.

# The modification subject
You will recreate the red clock example that you can download from the first post and that can be found at [Github](https://github.com/rovo89/XposedMods/tree/master/RedClock) as well. It includes changing the color of the statusbar clock to red and adding a smiley. I'm choosing this example because it is a rather small, but easily visible change. Also, it uses some of the basic methods provided by the framework.

# How Xposed works
Before beginning with your modification, you should get a rough idea how Xposed works (you might skip this section though if you feel too bored). Here is how:

There is a process that is called "Zygote". This is the heart of the Android runtime. Every application is started by it and it holds the central system services. This process is started by an `/init.rc` script when the phone is booted. The process start is done with `/system/bin/app_process`, which loads the needed classes and invokes the initialization methods.

This is where Xposed comes into play. When you install the framework, an [extended app_process](https://github.com/rovo89/Xposed) executable is copied to `/system/bin`. This extended startup process adds an additional jar to the classpath and calls methods from there at certain places. For instance, just after the VM has been created, even before the `main` method of Zygote has been called. And inside that method, we are part of Zygote and can act in its context.

The jar is located at `/data/xposed/XposedBridge.jar` and its source code can be found [here](https://github.com/rovo89/XposedBridge). Looking at the class [XposedBridge] (https://github.com/rovo89/XposedBridge/blob/master/src/de/robv/android/xposed/XposedBridge.java), you can see the `main` method. This is what I wrote about above, this gets called in the very beginning of the process. Some initializations are done there and also the modules are loaded (I will come back to module loading later).

# Method hooking/replacing
What really creates the power of Xposed is the possibility to "hook" method calls. When you do a modification by editing an APK and you touch the smali code, you insert/change the commands directly. If you want to do the same without editing the APK, there might be some dark ways to change the binary, compiled code. But that would require exactly the same code to be present that the mod was created for. Even if you decompile it at runtime and try to do changes to the smali code based on pattern search, this can be confused just by use of different variable ("register") numbers. So I decided to change the behaviour on the smallest unit that can be cleanly defined in Java: methods.

XposedBridge has a private, native method `hookMethodNative`. This method is implemented in the extended `app_process` as well. It takes a Method object that you can get via Java reflection and change the VM internal definition of the method. It will change the method type to "native" and link the method implementation to its own native, generic method. That means that every time the hooked method is called, the generic method will be called instead without the caller knowing about it. In this method, the method `handleHookedMethod` in XposedBridge is called, passing over the arguments to the method call, the `this` reference etc. And this method then takes care of calling methods that have registered for this method call. Those can change the arguments for the call, then call the original method, then do something with the result. Or skip anything of that. It is very flexible. Whatever is returned as a result from these methods is passed back to the original caller.

Ok, enough theory. Let's create a module now!

# Creating the project
A module is normal app, just with some special meta data and files. So begin with creating a new Android project. I assume you have already done this before. If not, the [official documentation] (http://developer.android.com/sdk/installing.html) is quite detailed. When asked for the SDK, I chose 4.0.3 (API 15), because this is what my phone is running on at the moment. I suggest you try this as well and do not start experiments yet. You don't need to create an activity because the modification does not have any user-interface. After answering that question, you should have a blank project.

<a name="definingmodules" />
# Making the project an Xposed module
Now let's turn the project into something loaded by Xposed, a module. The module list in the Xposed Installer looks for applications with a special meta data flag. You can create it by going to AndroidManifest.xml => Application => Application Nodes (at the bottom) => Add => Meta Data. The name should be `xposedmodule` and the value `true`. Leave the resource empty. You should repeat the same for `xposedminversion` and set it to the API version you are working with (see below). The XML source will now look like this:
```xml
<?xml version="1.0" encoding="utf-8"?>
<manifest xmlns:android="http://schemas.android.com/apk/res/android"
    package="de.robv.android.xposed.mods.tutorial"
    android:versionCode="1"
    android:versionName="1.0" >

    <uses-sdk android:minSdkVersion="15" />

    <application
        android:icon="@drawable/ic_launcher"
        android:label="@string/app_name" >
        <meta-data android:value="true" android:name="xposedmodule"/>
        <meta-data android:value="1.7.*" android:name="xposedminversion"/>
    </application>
</manifest>
```

Next, make the XposedBridge API known to the project. You could import the XposedBridge project and add it as a reference, but then Eclipse would try to install it (to a wrong location) when you test your app. So better download the XposedBridgeApi.jar from [here](https://github.com/rovo89/XposedMods/blob/master/XposedLibrary/XposedBridgeApi.jar?raw=true) and copy it to the root folder of your app. Then right-click on it and select Build Path => Add to Build Path.

As an alternative: Download the [XposedLibrary](https://github.com/rovo89/XposedMods/tree/master/XposedLibrary) project and import it into your Eclipse workspace. Then add a reference to it in your project as shown [here](http://developer.android.com/guide/developing/projects/projects-eclipse.html#ReferencingLibraryProject). This includes also some Preference UI classes you can use if you want to over some user settings. More might be added in the future. You can add the JAR as a library from this project and don't need to keep a copy for every module you develop.

> To find out the version of the API you are using, look in the Package Explorer under your project => Referenced Libraries => XposedBridgeApi.jar => assets => VERSION.

Now you can create a class for your module. Mine is named "Tutorial" and is in the package `de.robv.android.xposed.mods.tutorial`:
```java
package de.robv.android.xposed.mods.tutorial;

public class Tutorial {

}
```

For the first step, we will just do some logging to show that the module was loaded. What you have to know is that XposedBridge loads the modules by invoking their static `init` method.

The method signature can be found in the interface `MethodSignatureGuide` that is also in the JAR. You can find it in the Package Explorer under your project => Referenced Libraries => XposedBridgeApi.jar => de.robv.android.xposed => MethodSignatureGuide.class. Double-click on it and you will see the source code.

The signature is shown to be `void init(String startClassName);`. To make things easier to handle, Xposed calls only static methods (you can still hook instance methods!), so you have to imagine this for all methods you find there. As the Javadoc mentions, the `init` method has a `String` parameter, which contains a class to be started for some command line apps and which is `null` for the Zygote initialization. So let's only look at the Zygote process and apps started by it and write a log message for it:
```java
package de.robv.android.xposed.mods.tutorial;

import de.robv.android.xposed.XposedBridge;

public class Tutorial {
    public static void init(String startClassName) {
        if (startClassName != null)
            return;
        
        XposedBridge.log("yes! we were loaded!");
    }
}
```

This log method writes the message to the standard logcat (tag `Xposed`) and to /data/xposed/debug.log`.

The only thing that is still missing now is a hint for XposedBridge which classes contain the `init` method. This is done via a file called `xposed_init`. Create a new text file with that name in the `assets` folder. In this file, each line contains one fully qualified class name. In this case, this is `de.robv.android.xposed.mods.tutorial.Tutorial`.

# Trying it out
Save your files. Then run your project as Android application. As this is the first time you install it, you need to enable it before you can use it. Open the Xposed Installer app and make sure you have installed the framework. Then go to the "Modules" tab. You should find your app in there. Check the box to enable it. Then reboot. You will not see a difference of course, but if you check `/data/xposed/debug.log`, you should see something like this:
```
Loading Xposed...
Loading modules from /data/app/de.robv.android.xposed.mods.crtoffeffect-2.apk
  Loading class de.robv.android.xposed.mods.crtoffeffect.CrtOffEffect
Loading modules from /data/app/de.robv.android.xposed.mods.redclock-1.apk
  Loading class de.robv.android.xposed.mods.redclock.RedClock
Loading modules from /data/app/de.robv.android.xposed.mods.tutorial-1.apk
  Loading class de.robv.android.xposed.mods.tutorial.Tutorial
yes! we were loaded!
```

Voila! That worked. You now have an Xposed module. It could just be a bit more useful than writing logs...

# Exploring your target and finding a way to modify it
Ok, so now begins the part that can be very different depending on what you want to do. If you have modded APKs before, you probably know how to think here. In general, you first need to get some details about the implementation of the target. In this tutorial, the target is the clock in the statusbar. It helps to know that the statusbar and lots of other things are part of the SystemUI. So let's begin our search there.

Possibility one: Decompile it. This will give you the exact implementation, but it is hard to read and understand because you get smali format.
Possibility two: Get the AOSP sources (e.g. [here] (http://source.android.com/source/downloading.html) or [here] (http://grepcode.com/snapshot/repository.grepcode.com/java/ext/com.google.android/android/4.0.3_r1/) and look there. This can be quite different from your ROM, but in this case it is a similar or even the same implementation.
I would look at AOSP first and see if that is enough. If I need more details, look at the actual decompiled code.

You can look for classes with "clock" in their name or containing that string. Other things to look for are resources and layout used. If you downloaded the official AOSP code, you can start looking in `frameworks/base/packages/SystemUI`. You will find quite a few places where "clock" appears. This is normal and indeed there will be different ways to implement a modification. Keep in mind that you can "only" hook methods. So you have to find a place where you can insert some code to do the magic either before, after or replacing a method. Also you do not really know from where you were called, so you should hook methods that are as specific as possible because then you don't need to guess whether you where called from the intended location.

In this case, you might find that the layout `res/layout/status_bar.xml` contains a reference to a custom view with the class `com.android.systemui.statusbar.policy.Clock`. Multiple ideas might come to your mind now. The text color is defined via a `textAppearance` attribute, so the cleanest way to change it would be to change the appearance definition. However, the this is not possible with the Xposed framework and probably won't be (it's too deep in native code). Replacing the layout for the statusbar would be possible, but an overkill for the small change you are trying to make. Instead, look at this class. There is a method called `updateClock`, which seems to be called every minute to update the time:
```java
final void updateClock() {
    mCalendar.setTimeInMillis(System.currentTimeMillis());
    setText(getSmallTime());
}
```

That looks perfect for modifications because it is a very specific method which seems to be the only means of setting the text for the clock. If we add something after every call to this method that changes the color and the text of the clock, that should work. So let's do it.
> For the text color alone, there is an even better way, but that would make the tutorial even longer.

# Using reflection to find and hook a method
What do we already know? We have a method `updateClock` in class `com.android.systemui.statusbar.policy.Clock` that we want to intercept. We found this class inside the SystemUI sources, so it will only be available in the process for the SystemUI. Some other classes belong to the framework and are available everywhere. If we tried to get any information and references to this class directly in the `init` mehod, this would fail because it is the wrong process. So let's implement something to execute certain code only when a specified package is about to be loaded:
```java
package de.robv.android.xposed.mods.tutorial;

import de.robv.android.xposed.Callback;
import de.robv.android.xposed.XposedBridge;

public class Tutorial {
    public static void init(String startClassName) {
        if (startClassName != null)
            return;
        
        try {
            XposedBridge.hookLoadPackage(Tutorial.class, "handleLoadPackage", Callback.PRIORITY_DEFAULT);
        } catch (Throwable t) {
            XposedBridge.log(t);
        }
    }
    
    private static void handleLoadPackage(String packageName, ClassLoader classLoader) {
        if (!packageName.equals("com.android.systemui"))
            return;
        
        XposedBridge.log("we are in SystemUI!");
    }
}
```

With `hookLoadPackage` we rely on a helper in XposedBridge. The call says that whenever a package is about to be loaded, please call function `handleLoadPackage` in class `Tutorial`. Please note the `try .. catch` block. It is generally advisable to catch as much as possible. While exceptions are caught by the framework where possible, there are some situations where an exception could cause crashes. For example, when we hook a method and throw an exception in the handler, this will be passed on to the original caller, which might not expect to get a NoSuchMethodException etc. Catching exceptions means usually will mean that your modification does not work, but the process continues as usual. So we have a soft fallback, no bootloop etc.

The `handleLoadPackage` method has to have a signature as defined in in `MethodSignatureGuide` (see above). The name can be different, but the parameters and return value have to be the same. Whether I you define the method as private or public does not really matter because the framework makes it accessible anyway. So I used the most restrictive choice here.

Using the first parameter, we can easily check if we are in the correct package. Once we verified that, we get access to the classes in that packages with the ClassLoader from the second parameter. Now we can look for the `com.android.systemui.statusbar.policy.Clock` class and its `updateClock` method and tell XposedBridge to hook it:
```java
private static void handleLoadPackage(String packageName, ClassLoader classLoader) {
    if (!packageName.equals("com.android.systemui"))
        return;
    
    try {
        Method updateClock =
            Class.forName("com.android.systemui.statusbar.policy.Clock", false, classLoader)
            .getDeclaredMethod("updateClock");
        XposedBridge.hookMethod(updateClock, Tutorial.class, "handleUpdateClock", Callback.PRIORITY_DEFAULT);
    } catch (Exception e) {
        XposedBridge.log(e);
    }
}

private static Object handleUpdateClock(Iterator<Callback> iterator, Method method, Object thisObject, Object[] args) throws Throwable {
    Object result = XposedBridge.callNext(iterator, method, thisObject, args);
    return result;
}
```

The `Class.forName(..).getDeclaredMethod(..)` stuff is normal Java reflection. If the method had parameters, you would have to specify them here. Again, exceptions are caught because we do not want the SystemUI loading to crash just because we had a typo in the class name or so.

Once we have a reference to the method, we use `hookMethod` to intercept it. The method signature of the callback (here method `handleUpdateClock`) can be found in `MethodSignatureGuide` as well. The implementation as shown above will just call the original method as if the method had not been hooked.

XposedBridge keeps a list of registered callbacks for each hooked method, and with the `callNext` you well.. call the next one. Those with highest priority (as defined in hookMethod) are called first. The original method has always the lowest priority. So if you have hooked a method with callbacks A (prio high) and B (prio default), then whenever the hooked method is called, A will be called instead. When (and if) A calls `callNext`, it will call B with that. And when/if B calls `callNext`, it will call the original method with that. So A could influence the arguments B gets to see, which could further change them before passing them on. The result of the original method can be processed by B first, but A has the final word what the original caller gets. You are not forced to use `callNext` though. If you want to return a different result anyway, you can do so. No need to call the original method and then discard the result.

# Final steps: Execute your own code before/after the method call
Alright, you have now a method that is called every time the `updateClock` method is called, with exactly that context (i.e. you're in the SystemUI process). Now let's modify something.

First thing to check: Do we have a reference to the concrete Clock object? Yes we have, it's in the `thisObject` parameter. So if the method was called with `myClock.updateClock()`, then `thisObject` would be `myClock` (or rather the reference it contains, you cannot change the variable in the calling context).

Next: What can we do with the clock? If you have a look at the code of the `Clock` class, you will see that it inherits from `TextView`. So you can use methods like `setText`, `getText` and `setTextColor` once you have casted the `Clock` reference to `TextView`.

So here is the complete source code:
```java
package de.robv.android.xposed.mods.tutorial;

import java.lang.reflect.Method;
import java.util.Iterator;

import android.graphics.Color;
import android.widget.TextView;
import de.robv.android.xposed.Callback;
import de.robv.android.xposed.XposedBridge;

public class Tutorial {
    public static void init(String startClassName) {
        if (startClassName != null)
            return;
        
        try {
            XposedBridge.hookLoadPackage(Tutorial.class, "handleLoadPackage", Callback.PRIORITY_DEFAULT);
        } catch (Throwable t) {
            XposedBridge.log(t);
        }
    }
    
    private static void handleLoadPackage(String packageName, ClassLoader classLoader) {
        if (!packageName.equals("com.android.systemui"))
            return;
        
        try {
            Method updateClock =
                Class.forName("com.android.systemui.statusbar.policy.Clock", false, classLoader)
                .getDeclaredMethod("updateClock");
            XposedBridge.hookMethod(updateClock, Tutorial.class, "handleUpdateClock", Callback.PRIORITY_DEFAULT);
        } catch (Exception e) {
            XposedBridge.log(e);
        }
    }
    
    private static Object handleUpdateClock(Iterator<Callback> iterator, Method method, Object thisObject, Object[] args) throws Throwable {
        Object result = XposedBridge.callNext(iterator, method, thisObject, args);
        try {
            TextView tv = (TextView) thisObject;
            String text = tv.getText().toString();
            tv.setText(text + " :)");
            tv.setTextColor(Color.RED);
        } catch (Exception e) {
            XposedBridge.log(e);
        }
        return result;
    }
}
```

# Be happy about the result
Now install/start your app again. As you have already enabled it in the Xposed Installer when you started it the first time, you do not need to do that again, rebooting is enough. However, you will want to disable the red clock example if you were using it. Both use the default priority for their `updateClock` handler, so you cannot know which one will win (it actually depends on the string representation of the handler method, but don't rely on that).

# Conclusion
I know that this tutorial was very long. But I hope you can now not only implement a green clock, but also something completely different. Finding good methods to hook is a matter of experience, so start with something rather easy. Try using the `log` functions a lot in the beginning to make sure that everything is called when you expect it. And now: Have fun!