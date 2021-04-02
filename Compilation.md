# vs2013 + boost 1.55
1. Extract to a folder, example: c:\Boost
2. Run bootstrap.bat
3. Run b2.exe\
You can read [b2 options](https://boostorg.github.io/build/manual/master/index.html) and
set only needed options, anyway compiled it have 2gb space
4. Run bjam.exe
5. In the visual studio right click in your project(example MainUpdated) and go to Properties
6. In the left panel go to C/C++ directories and in the Additional Include directories add\
the C:\Boost folder and in Additional Library Directories add the C:\Boost\Stage\Lib (under Linker)
7. Now you can compile the project

# vs2019 + boost 1.75
Same as [vs2013 + boost 1.55](#vs2013--boost-155).\
_But i didnt run bjam.exe._\
But you need to install **ATL** from **vs installer**.\
And add libs + include to project Game.

ATL path for my system (win10 x64)\
include: C:\Program Files (x86)\Microsoft Visual Studio\2017\BuildTools\VC\Tools\MSVC\14.16.27023\atlmfc\include;\
libs: C:\Program Files (x86)\Microsoft Visual Studio\2017\BuildTools\VC\Tools\MSVC\14.16.27023\atlmfc\lib\x86;

After, `you cant build project`, you will be getting errors and warnings.\
They easy to fix, but you can check my commit:\
https://github.com/samik3k/mu_online_lgnd/commit/b5ba65fb0572b74850ef88e6582869e93d567b8c

## Common.lib
If you have error on compilation, just build Common first, then other 4 project