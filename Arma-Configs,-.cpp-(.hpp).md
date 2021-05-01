Arma Configs are written in it's C++ -alike language for it's PreProcessor/ConfigParser, and compiled by Arma it self .

## Commands

`#define <<variableName>> <<string>>` creates a variable, which's name will be replaced with the value, in the following code .

`#include <<pathToFile>>` adds the whole content of the file as if it would be on the next line .  
The relative path is from **location of the file that contain the command** ("active directory") .

Full [description](https://community.bistudio.com/wiki/PreProcessor_Commands) .

## Inheritance

If you more than 1nce use the same inheritance in a class, within a file, Arma behaves unexpectedly . For example :
```
class t {
    <<..>>
};
class t1 {
    class t2: t {
        <<..>>
    };
};
class t3: t1 {
    class t2: t {        //this exact line will only delete everything from t2 ;
        <<..>>
    };
};
```

The same is if instead of defining, you recall/insert the `t1`, from other Addon .

(its not something that you probably would do, but the default and a lot of modded configs in Arma is a complete mess, with non sense and inconsistent inheritances met all the time, so just add this to your watching-out list)

### Recall/Insert from other Addon / requiredAddons [*](https://community.bistudio.com/wiki/Class_Inheritance#External_base_classes)

To insert already processed/"loaded" configs from other Addon:

```
class name_of_class_1;        //A one from configs from other Addon
class name_of_junkClass_1: name_of_class_1 {
    class name_of_subClass_1;        //A one from configs from other Addon
};

class name_of_newClass: name_of_class_1 {
    class name_of_subClassToUpdate: name_of_subClass_1 {
        <<..>>
    };
};
```

This is required to be done for each inserted class that is selected for Inheritance, so:

```
class name_of_class_1_;        //A one from configs from other Addon
class name_of_junkClass_1_: name_of_class_1_ {
    class name_of_subClass_1_;        //A one from configs from other Addon
};
class name_of_class_2_;        //A one from configs from other Addon, which is Inherited from [name_of_class_1_]

class name_of_newClass_: name_of_class_2_ {
    class name_of_subClassToUpdate_: name_of_subClass_1_ {        //Won't work
        <<..>>
    };
};
```

The Addons processing order is ensured by `requiredAddons` array configs-item.

## Scope [*](https://community.bistudio.com/wiki/CfgVehicles_Config_Reference#scope)

`scope = 2;`

Default = 0 .

### 0 "private"

Only other classes inherit this class. It is not createVehicle -able, neither can be accessed via the Mission Editor.

### 2 "public"

Any classes declared public are CamCreateabale [d], and selectable via Mission Editor.

### 1 "protected"

Identical to public, except the class will not be listed in the Mission Editor. A very common form of use for this is
```
class vegetables {
	scope = protected;
	VehicleClass = "Fruit and Onions";	// a generic group in mission editor
	displayName = "Generic Vegetable";
	namesound = whatever;
	icon = "vegetableIcon.paa";
	// put any other common characteristics in here
};
class GreenOnions : vegetables {
	scope = public;
	displayName = "Green Onion;
}
class PurpleOnion : vegetables {
	<<..>>
}
```

Protected classes are CamCreatable in the mission.sqm.

Protected classes are useful to 'hide' obsolete models that are still required to maintain compatibility with older missions. Ie older missions will still be playable, but newly created ones will only 'get at' the newer improvements specified in a public class. This
