# PrintHelp()
Prints help.

Examples:

`SynnScript.PrintHelp()`

# Create(item, parent, name)
Creates anything.

Examples: 

`SynnScript.Create("Folder", game.Workspace, "PartsFolder")`

`SynnScript.Create("BoolValue", game.ReplicatedStorage, "IsItPizzaTime")`

# ChangeProperties(path, itemname, propertie, valuea, valueb, valuec)
Changes values of created objects by SynnScript or not.

Examples: 

`SynnScript(game.Workspace, "Part", "BrickColor", "Red")`

`SynnScript("Created", "IsNukeOn", "BoolValue", true)`

Current Properties Names:
BoolValue
BrickColor
TeamColor

Note - if you make the first value(path) Created it will auto find the object if it's made with the Create() command!



