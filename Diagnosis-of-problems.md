 * Check write/modify permissions of the directory where Magic Builder is placed.
 * Put modified files into `source\` directory to build your own source code

 Do you have a trouble? Please, follow these steps:
 
  1) Open `build_pvpgn.bat` and change var "`set LOG=true`" at beginning of the file. 
  
  2) Start `build_pvpgn.bat` and then `.log` files will appear in the same directory when the process is finished. 
  
  3) Attach logs to your message in the [Issues list](https://github.com/HarpyWar/pvpgn-magic-builder/issues):
    * cmake.log
    * visualstudio.log
    * build\CMakeCache.txt
    * build\CMakeFiles\CMakeError.log
    * build\CMakeFiles\CMakeOutput.log
  
  4) Add info about your OS version and processor architecture (x86/x64).

_*Note: Magic Builder can't build PvPGN 1.8.5. It works with [PvPGN 2.x](https://github.com/HarpyWar/pvpgn) only.*_