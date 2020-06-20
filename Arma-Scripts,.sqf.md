### Init
Scripts can be defined as [Arma Functions](https://community.bistudio.com/wiki/CfgFunctions), in cfgFuntions Config class, and called from events or other scripts as variables with these names `<<configTag>>_fnc_<<configName>>`.

They also can be defined and/or called from mission event script files: https://community.bistudio.com/wiki/Event_Scripts;

### SQF language
[d]

You can relate any amount of commands like that :
```
player globalchat str (position player nearEntities <<"50" | ..>>);
```
But for such set of commands, you may/{probably will} not receive an error message if it fails/ has an error . It should not happen if you do not use parentheses .
```
_v=position player nearObjects 50;
player globalchat str _v;
```