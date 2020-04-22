[<- Home](https://github.com/GlitchedCode/gameofliferemastered/wiki)

## Species

As the game is developed following OOP principles, each unit's Species determines a series of aspects about the unit itself.

+ **Starting Health Points** (HP): if these go to zero, the unit dies.
+ **Population and Hostility Rules**: if one or both of these Rules' requirements are not met, the unit loses 1HP.
+ **Attack Rule**: if this Rule's requirements are met, the unit may attack a neighboring unit in the specified direction (*refer to [How the game works](https://github.com/GlitchedCode/gameofliferemastered/wiki/How-the-game-works)*).
+ **Reproduction Rule**: if this Rule's requirements are met, the unit may play a role in giving birth to a neighboring unit in the specified direction (*refer to [How the game works](https://github.com/GlitchedCode/gameofliferemastered/wiki/How-the-game-works)*).
+ **Independent Action**: a set of actions performed by the unit at the end of the turn if its HP will not change in the following turn.

## Rules

**Rules** are objects that encapsulate a `test(Object value)` boolean function. In the code, these are only used on Integer objects to check for reproduction and survival requirements.

+ **RangeSelector**: Returns true if the tested argument is in a static range.
+ **IntegerSetSelector**: Returns true if the tested argument is contained in a static set.

## States

An Unit's state will directly affect these actions:
+ **Reproduction**: An additional operation may be performed on the unit's result for the boolean Reproduction function.
+ **Attack**: An additional operation may be performed on the unit's result for the boolean Attack function.
+ **Independent Action**: Executed with the same premises as each species' Independent Action as an additional action that only affects the host unit.