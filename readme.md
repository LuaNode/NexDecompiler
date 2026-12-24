# Info

A decompiler made for Roblox in pure luau. It is based on a [Decompiler](https://github.com/NEXEmulator/Emulator/blob/main/Decompiler.luau) made by [NEX](https://github.com/NEXEmulator)

## How to use?

```lua
local Decompiler = loadstring(game:HttpGet("https://raw.githubusercontent.com/LuaNode/NexDecompiler/refs/heads/main/Decompiler.lua"))()

getgenv().decompile = function(target)
    local class = typeof(target) == "Instance" and target.ClassName
    local allowed = class == "LocalScript"
        or class == "ModuleScript"
        or (class == "Script" and target.RunContext == Enum.RunContext.Client)

    if not allowed then
        return "-- cannot decompile server scripts"
    end

    local bytecode = getscriptbytecode(target)
    if not bytecode or bytecode == "" then
        return "-- script was empty"
    end

    return Decompiler.MCBToLuau(bytecode)
end
```

`MCBToLuau` is for the bytecode Roblox gives you. `BytecodeToLuau` is for standard bytecode from the Luau command line compiler.

## Credits

Nex Decompiler by [LuaNode](https://github.com/LuaNode), with its source borrowed from [NEX](https://github.com/NEXEmulator).