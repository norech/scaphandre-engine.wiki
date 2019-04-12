# Install Scaphandre Engine

## With the installer

Download installer archive from [releases](https://github.com/norech/scaphandre-engine/releases), extract it into a new folder and then run `ScaphandreInstaller.exe`.

## With command line

Download installer archive from [releases](https://github.com/norech/scaphandre-engine/releases), extract it into a new folder and open a new command prompt window inside of this folder, then run the batch file with following command:
```bat
install.bat <subnautica path>
```

# Your first mod

You may now want to create a mod. To do it, you will need Visual Studio 2017 or another IDE supporting the creation of projects using .NET Framework.

You will need to create a shared library project targeting .NET Framework 3.5.

After that, you will need to have the modding API, downloadable from [releases](https://github.com/norech/scaphandre-engine/releases), and extract all DLL files somewhere you know. In your new project, you will need to add references to those DLL.

Now you will need to create a main class for your mod. It will be loaded by ScaphandreEngine and be the entry point of your mod.
You should be sure that it extends `Mod` and have a `ModInfo` annotation like below.

```csharp
using ScaphandreEngine;

namespace MyMod
{
    [ModInfo(
        name="MyMod",
        version="1.0.0"
    )]
    public class Main : Mod
    {
        public override void Initialize()
        {
            // This code will be run when the plugin is initialized
        }
    }
}
```

## Create a command

To create a command, you will need to create a class extending `CommandHandler`. Your class should be like this: 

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

After you've created this class, you will need to register it into the registry of your mod using the `RegisterCommand` method of an `GameRegistry` instance. You can get one using `GameRegistry.ForMod(this)`.

```csharp
using ScaphandreEngine;

namespace MyMod
{
    [ModInfo(
        name="MyMod",
        version="1.0.0"
    )]
    public class Main : Mod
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