# Install Engine

## Easy way

Download patcher archive from [releases](https://github.com/norech/scaphandre-engine/releases) and execute the `install.bat` file.

If you didn't installed Subnautica using Steam or changed the default install path, the command prompt can ask you to provide the path where you installed Subnautica.

Now you will be able to put Scaphandre-compatible mods into the newly created `Mods` folder at root of the Subnautica installation path.

# Your first mod

You may want to create a mod now. To do it you will need Visual Studio 2017 or another IDE supporting the creation of projects using .NET Framework.

You will need to create a shared library project targeting .NET Framework 3.5.

After that, you will need to have the modding API, downloadable from [releases](https://github.com/norech/scaphandre-engine/releases), and extract all DLL files somewhere you know. In your new project, you will need to add references to those DLL.

Now you will be able to create a class with the same name as its namespace like below. In our examples, we will name it `MyMod`.

```csharp
using ScaphandreEngine;

namespace MyMod
{
    public class MyMod : Mod
    {
        public override void Initialize()
        {
            // This code will be run when the plugin is initialized
        }
    }
}
```

## Create a command

```csharp
using ScaphandreEngine;

namespace MyMod
{
    public class MyMod : Mod
    {
        public override void Initialize()
        {
            var registry = GameRegistry.ForMod(this);

            //...

            registry.RegisterCommand(new CustomCommand());
            
            //...
        }
    }
}
```


```csharp
using System.Collections.Generic;
using ScaphandreEngine;

namespace MyMod
{
    public class CustomCommand : CommandHandler
    {
        public override string GetName()
        {
            return "custom";  // The command name
        }

        public override void Execute(Hashtable<string> args)
        {
            // The code here will be called when the command is executed
        }
    }
}
```