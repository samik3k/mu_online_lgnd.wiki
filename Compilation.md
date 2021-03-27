# vs2013 + boost 1.55
1. Extract to a folder, example: c:\Boost
2. Run bootstrap.bat
3. Run b2.exe
4. Run bjam.exe
5. In the visual studio right click in your project(example MainUpdated) and go to Properties
6. In the left panel go to C/C++ directories and in the Additional Include directories add the C:\Boost folder and in Additinal Library Directories add the C:\Boost\Stage\Lib  (under Linker)
7. Now you can compile the project