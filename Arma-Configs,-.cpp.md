Arma Configs are written in it's C++ -alike language for it's PreProcessor/ConfigParser, and compiled by Arma it self .

### Commands

`#define <<variableName>> <<string>>` creates a variable, which's name will be replaced with the value, in the following code .

`#include <<pathToFile>>` adds the whole content of the file as if it would be on the next line .  
The relative path is from **location of the file that contain the command** ("active directory") .

Full [description](https://community.bistudio.com/wiki/PreProcessor_Commands) .

### inheritance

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
The same is if instead of defining, you recall/insert the `t1` from 1 of `requiredAddons` by `class t1;` .

Its probably not something that you would do, but the default and a lot of modded configs in Arma is a complete mess, with non sense and inconsistent inheritances met all the time, so just add this to your watching-out list .