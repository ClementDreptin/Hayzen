# Hayzen

Hayzen is a dynamic library (DLL) for RGH/Jtag/Devkit Xbox 360s that contains mods for different games.

## Features

### Game detection

![MW2 Multiplayer Detected](./resources/screenshots/mw2-xnotify.png)

### A mod menu

![MW2 Multiplayer Detected](./resources/screenshots/mw2-menu.png)

#### Supported games

- Call of Duty 4: Modern Warfare - TU4 Multiplayer (latest version)
- Call of Duty: World at War - TU7 Multiplayer (latest version)
- Call of Duty: Modern Warfare 2 - TU9 Multiplayer (latest version)
- Call of Duty: Modern Warfare 2 - TU9 Special Ops (latest version)
- Call of Duty: Modern Warfare 2 - Pre Alpha 482 Multiplayer (`default_mp.xex`)
- Call of Duty: Modern Warfare 2 - Pre Alpha 482 Special Ops (`default.xex`)
- Call of Duty: Modern Warfare 3 - TU24 Multiplayer (latest version)
- Call of Duty: Modern Warfare 3 - TU24 Special Ops (latest version)
- Call of Duty: Ghosts - Alpha (May 9th 2013 build, `2-iw6mp.exe`)
- Call of Duty: Future Warfare (NX1, `5-nx1mp_demo.xex`)

### Running debug builds (`2-iw6mp.exe` and `5-nx1mp_demo.xex`)

> [!IMPORTANT]
> There used to be a feature that allowed you to run debug builds without using any other plugin. Another popular plugin with the same feature is [HvP2.xex](https://github.com/XeAssert/HvP2).
> This feature has been removed and you should use [openxbdm](https://github.com/landaire/openxbdm) instead. If you already use xbdm.xex, replace it with openxbdm and make sure the file on you console is still named xbdm.xex. If you don't use xbdm.xex, you should use openxbdm alongside Hayzen.xex if you want to run debug builds.

### Why removing a feature and suggesting another plugin that's not HvP2.xex?

The reason why debug builds normally cannot run without a devkit or RGLoader is because those builds request features that are normally exposed by xbdm.xex. The popular version of xbdm.xex for retail consoles is not maintained anymore and doesn't have those features, so when the game requests them it fails and the game can't start. HvP2.xex and Hayzen.xex were basically "extending" xbdm.xex and providing those features. Ideally, the retail version of xbdm.xex should provide those features, and that's where openxbdm comes in. It's a more complete implementation of the XBDM protocol used by devkits that supports those features requested by the debug builds.

## Installation

### Normal use

- Download the latest binary from the [releases](https://github.com/ClementDreptin/Hayzen/releases).
- Load the module either by setting it as a Dashlaunch plugin or by using an external tool to load modules, such as [ModuleLoader](https://github.com/ClementDreptin/ModuleLoader) :wink:.

### Development

Clone the repository and the submodule:

```
git clone --recursive https://github.com/ClementDreptin/Hayzen.git
```

#### Requirements

- Having the Xbox 360 Software Development Kit (XDK) installed.
- Xbox 360 Neighborhood set up with your RGH/Jtag/Devkit registered as the default console (only necessary if you wan't to deploy to your console automatically).

#### Visual Studio 2010

Open `Hayzen.sln` in Visual Studio.

### Any other environment

Xbox 360 projects can't be built with the 64-bit version of MSBuild, you need to run the 32-bit version. You can make yourself an alias for convenience:

```PS1
# Create an alias to the 32-bit version of MSBuild named msbuild
# The default installation path of VS2026 is C:\Program Files\Microsoft Visual Studio\18\Community
Set-Alias msbuild "<path_vs2026>\MSBuild\Current\Bin\MSBuild.exe"
```

Now run `msbuild` to compile the plugin and deploy it to your console.

#### About the deployment

If you don't want to deploy to your console automatically, you can exclude the deployment from the build in `Configuration Properties > Console Deployment > General > Excluded From Build` in Visual Studio, or by adding `<ExcludedFromBuild>true</ExcludedFromBuild>` to `Project.ItemDefinitionGroup.Deploy` in `Hayzen.vcxproj`.

If you still want to deploy but are not satisfied with the deploy location on the console, you can change it in `Configuration Properties > Console Deployment > Copy To Hard Drive > Deployment Root` in Visual Studio, or by changing `Project.PropertyGroup.RemoteRoot` in `Hayzen.vcxproj`.

#### About the debug configuration

The `Debug` build configuration **does NOT** use the debug runtime nor the default debug libraries, this is due to extra checks being done in the debug version of XAPI (`xapilibd.lib`) that trigger a kernel exception (`stop code 0xf4: CRITICAL_OBJECT_TERMINATION`) when using function hooks. This happens when the game is trying to jump back to its original code, which lives in the address space of the plugin and not its own while the hook is active.

Because we are not linking against the default debug libraries, the debug build has to use the release builds of [XexUtils](https://github.com/ClementDreptin/XexUtils) and [mINI](https://github.com/ClementDreptin/Hayzen/tree/master/deps/mINI).
