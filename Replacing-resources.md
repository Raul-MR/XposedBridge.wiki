Xposed makes it easy to replace resources, for example images or strings. Here is how:

# Simple resources
```java
public static void init(String startClassName) {
	if (startClassName != null)
		return;
	
	try {
		XResources.setSystemWideReplacement("android", "bool", "config_unplugTurnsOnScreen", false);
		XposedBridge.hookInitPackageResources(Example.class, "handleInitPackageResources", Callback.PRIORITY_DEFAULT);
	} catch (Throwable t) {
		XposedBridge.log(t);
	}
}

@SuppressWarnings("unused")
private static void handleInitPackageResources(String packageName, XResources res) {
	// replacements only for SystemUI
	if (!packageName.equals("com.android.systemui"))
		return;
	
	// different ways to specify the resources to be replaced
	res.setReplacement(0x7f080083, "YEAH!"); // WLAN toggle text. You should not do this because the id is not fixed. Only for framework resources, you could use android.R.string.something
	res.setReplacement("com.android.systemui:string/quickpanel_bluetooth_text", "WOO!");
	res.setReplacement("com.android.systemui", "string", "quickpanel_gps_text", "HOO!");
	res.setReplacement("com.android.systemui", "integer", "config_maxLevelOfSignalStrengthIndicator", 6);
}
```

This is for "simple" replacements where you can give the replacement value directly. This works for: Boolean, Color, Drawable, Integer, int[], String and String[].

As you can see, there are a few different ways to set a replacement resource. For those resources that are part of the framework and that should be replaced in all apps, you call `XResources.setSystemWideReplacement(...)` in the `init` method. For app-specific resources, you register a callback via `hookInitPackageResources` and call `res.setReplacement` there. If you add a replacement for a framework resource here, it will only be valid for this app (calling `setSystemWideReplacement` will not behave as you expect at this time).

# Complex resources
More complex resources (like layouts) have to be referenced from your module's resources. Let's say you want to replace an icon. Here is the code:
```java
package de.robv.android.xposed.mods.tutorial;

import android.content.res.XModuleResources;
import android.content.res.XResources;
import de.robv.android.xposed.Callback;
import de.robv.android.xposed.XposedBridge;

public class Tutorial {
	private static final String MODULE_PATH = null; // injected by XposedBridge
	
	public static void init(String startClassName) {
		if (startClassName != null)
			return;
		
		try {
			XposedBridge.hookInitPackageResources(Tutorial.class, "handleInitPackageResources", Callback.PRIORITY_DEFAULT);
		} catch (Throwable t) {
			XposedBridge.log(t);
		}
	}
	
	@SuppressWarnings("unused")
	private static void handleInitPackageResources(String packageName, XResources res) {
		// replacements only for SystemUI
		if (!packageName.equals("com.android.systemui"))
			return;
		
		XModuleResources modRes = XModuleResources.createInstance(MODULE_PATH, res);
		res.setReplacement("com.android.systemui", "drawable", "some_icon", modRes.fwd(R.drawable.myicon));
	}
}
```

Then you add "res/drawables/myicon.png" to your module, which should replace "some_icon" in the SystemUI package. The same technique works also for layouts, drawables, all the resource types mentioned above and a few more. And you can make use of [qualifiers](http://developer.android.com/guide/topics/resources/providing-resources.html#AlternativeResources), for example if you need different resources for landscape or lower densities.
Also you will probably need this if the original resource uses qualifiers. You cannot replace only the landscape version of a layout for example, you always replace the whole layout.

> By the way, the `MODULE_PATH` declaration might look strange to you because it is initialized with a `NULL` value. But if you declare it in the way seen above, Xposed will set it to the path of your module.

# Modifying layouts
Although you can replace layouts completely as described above, you should remember some downsides of this. You have to copy the complete layout from the original, which reduces compatibility with other ROMs. Themes might be lost. And only one module can replace a layout. If you two modules try to, the last one will win.

As a good alternative, you can use post-inflate hooks. This is what you do:
```java
private static void handleInitPackageResources(String packageName, XResources res) {
	if (packageName.equals("com.android.systemui")) {
		try {
			res.hookLayout("com.android.systemui", "layout", "tw_status_bar", XposedTweakbox.class, "handleStatusbarInflated", Callback.PRIORITY_DEFAULT);
		} catch (Exception e) { XposedBridge.log(e); }
	}
}

private static void handleStatusbarInflated(View view, ResourceNames resNames, String variant, XResources res) {
	try {
		TextView clock = (TextView) view.findViewById(res.getIdentifier("clock", "id", "com.android.systemui"));
		clock.setTextColor(Color.RED);
	} catch (Exception e) { XposedBridge.log(e); }
}
```
The method `handleStatusbarInflated` is called whenever the layout "tw_status_bar" has been inflated. You get the just created view as a parameter and can modify it as needed. You also get the parameters `resNames` to identify which layout the method was called for (in case you are using the same method for multiple layouts) and `variant`, which might for example contain `layout-land` if that it is the version of the layout that was loaded. The last parameter `res` helps you to get IDs or additonal resources from the same source as the layout.