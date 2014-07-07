*[Development Kit](https://github.com/HarpyWar/pvpgn-magic-builder/releases/tag/pvpgn-dev-kit) is a Visual Studio solution for easy start developing PvPGN 2.x*

There is no incompatibility with *Magic Builder*. You can put files from the development kit to a magic builder directory, and use it together.
For instance, you have edited some code in a Visual Studio using `pvpgn.sln`, and then you can run *Magic Builder* to build a console version of the PvPGN, that can be deployed on your Windows server.

#### How to use
1. Extract files from archive into any directory
2. Put the source code to the directory `source` (download it [from here](https://github.com/HarpyWar/pvpgn/archive/master.zip))
3. Open `pvpgn.sln`
4. Run F5 and enjoy for debugging!
5. Login with built-in accounts `admin` or `user` (passwords are the same as usernames).
Admin has all admin rights including command groups `1-8`.
User has no rights.

#### Notes
`ready` - working directory with PvPGN files and executables

`build` - there are mysql, zlib header files, "atlmfc" include files for VC++ Express, and project files for Visual Studio

`source` - PvPGN source code must be here

-------------------

#### How it was made (draft)

First build project using Magic Builder.

Then remove all rudimantary files in build except `pvpgn.sln` and `*.vcxproj`, `*.vcxproj.filters` according to other projects and move it into `build\projects\`

*pvpgn.sln*
* remove `ALL_BUILD`, `INSTALL`, `ZERO_CHECK`
* remove build types: `MinSizeRel`, `RelWithDebInfo`
* `src\` &rarr; `build\projects\`

*projects*
* remove `CMAKE_INTDIR` arg from the command line arguments section
* remove whole `<ItemGroup>` with nested `<CustomBuild>` where cmake found
* remove `MinSizeRel` and `RelWithDebInfo` build types
* remove project reference `ZERO_CHECK`
* `C:/pvpgn-magic-builder/build/src/` &rarr; `$(ProjectDir)`
* `C:\pvpgn-magic-builder\build;` &rarr; `$(ProjectDir)..\..\atlmfc;$(ProjectDir)..\;$(ProjectDir)..\..\..\source\src;` (1) atlmfc, 2) config.h, 3) source dir )
* `C:\pvpgn-magic-builder\source\" &rarr; `$(ProjectDir)..\..\source\`
* (bnetd) `C:\pvpgn-magic-builder\module\include\` &rarr; `$(ProjectDir)..\..\`
* (bnetd) `zlib\1.2.8" &rarr; `..\..\zlib`
* (bnetd) `mysql\5.6.19" &rarr; `..\..\mysql`
* (bnetd) `lua\5.1" &rarr; `..\..\lua`
* (bnetd, d2cs, d2dbs) &rarr; PvPGN.exe, D2CS.exe, D2DBS.exe
* `C:\pvpgn-magic-builder\build\src\PROJECTNAME\Release\` &rarr; `$(SolutionDir)ready`
* `C:\pvpgn-magic-builder\build\src\PROJECTNAME\Debug\` &rarr; `$(SolutionDir)ready`

*projects.vcxproj.filters*
* remove `<ItemGroup>` with `CMakeLists.txt`

*projects.vcxproj.user* (new file for each project to set Working Directory)
```
<?xml version="1.0" encoding="utf-8"?>
<Project ToolsVersion="12.0" xmlns="http://schemas.microsoft.com/developer/msbuild/2003">
  <PropertyGroup Condition="'$(Configuration)|$(Platform)'=='Debug|Win32'">
    <LocalDebuggerWorkingDirectory>$(ProjectDir)..\..\..\ready</LocalDebuggerWorkingDirectory>
    <DebuggerFlavor>WindowsLocalDebugger</DebuggerFlavor>
  </PropertyGroup>
  <PropertyGroup Condition="'$(Configuration)|$(Platform)'=='Release|Win32'">
    <LocalDebuggerWorkingDirectory>$(ProjectDir)..\..\..\ready</LocalDebuggerWorkingDirectory>
    <DebuggerFlavor>WindowsLocalDebugger</DebuggerFlavor>
  </PropertyGroup>
</Project>
```