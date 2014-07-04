*Development Kit is a Visual Studio solution for easy start developing PvPGN 1.99.*

Download it from [http://pvpgn.pro/download/pvpgn-development-kit.zip]


= How to use =
 # Extract files from development-kit.zip to directory "C:\pvpgn\" (it's important!)
 # Put the source code to directory `"source"` (for example, download it from [https://github.com/HarpyWar/pvpgn/archive/master.zip])
 # Open `pvpgn.sln`
 # Run F5 and enjoy for debugging!
 # Login with built-in accounts `"admin"` or `"user"` (passwords are the same as usernames).
Admin has all admin rights including command groups `1-8`.
User has no rights.

= Notes =
`ready` - working directory with PvPGN files and executables

`build` - there are mysql, zlib header files, "atlmfc" include files for VC++ Express, and project files for Visual Studio

`source` - PvPGN source code should be here


There is no incompatibility with *Magic Builder*. You can put files from the development kit to a magic builder directory, and use it together.

For example, you change some code in the Visual Studio using `pvpgn.sln`, and then you can run *Magic Builder* to build a console version of the PvPGN, to deploy on your Windows server.


= How it was created =

 # Create build directory according [the http://harpywar.com/?a=articles&b=2&c=1&d=71 article], create `"atlmfc"`, `"cmake"`, `"mysql"` and `"zlib"` directories in "build" and copy all the needed files there
 # Move `build\pvpgn.sln` -> `pvpgn.sln` and replace `"src\"` -> `"build\src\"` in the solution file
 # Add include path `"$(SolutionDir)build\atlmfc"` in propertis of projects bnetd, d2cs, d2dbs
 # Change `General > Output` to `"$(SolutionDir)ready"` in all exe projects
 # Change `Debugging > Working directory` to `"$(SolutionDir)ready"`
 # Change `General > Target` name to `"pvpgn"`
 # Do steps 2-6 for `Debug` and `Release` modes
 # Remove unused build modes (`MinSizeRel, RelWithDebInfo`)
 # Remove unused projects (`BUILD_ALL, INSTALL, ZEROCHECK, RUN_TESTS`)