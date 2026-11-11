![custom_error_icons.png](https://raw.githubusercontent.com/Victoria-3-Modding-Co-op/Community-Mod-Framework/refs/heads/main/docs/images/custom_error_icons.png)

CMF contains a feature to toggle the error_deer icon to between iconic characters from the V3 modding community. There is also support for adding a custom icon to the choices.

## Setup:
### 1) Create your custom icon definition
This framework uses an IG trait saved to a global variable. The IG trait needs the following defined:
- `texture` the framework uses the texture of the IG trait as the displayed icon
- The localization keys `<ig_trait>` and `<ig_trait>_desc`. The name key is called as a tooltip to provide the origin of the icon. The desc key is used to provide the error counter text.

Example (from Kingdom of God):
```
kog_error_deer = {
	icon = "gfx/interface/error_christ.dds"
}

 kog_error_deer: "Provided by the mod: $dlc_kog$"
 kog_error_deer_desc: "#bold #italic We have [ErrorDeer.NumberOrErrors|v] Sin(s)! Go to Church!#!#!"
```

### 2) Add your custom icon to the selector
Call the effect `com_add_custom_error_deer_icon` and pass in your ig trait.
Example (from Kingdom of God):
```
com_add_custom_error_deer_icon = {
	icon = kog_error_deer
}
```

### 3) Select your custom icon
Select an icon from the selector by using the `...` button visible when mousing over the error_deer widget

NOTE: Currently, each use of com_add_custom_error_deer_icon removes any prior custom icons. This framework will be expanded to allow for an indefinite number of custom icons and to automatically switch to the most recent icon added. There will be no scripting change from the perspective of the user.