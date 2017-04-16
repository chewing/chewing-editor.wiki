## Requirements
*   [CMake](https://www.cmake.org/) >= 3.0.0
*   gcc >= 4.8 or Visual Studio Express 2012
*   [libchewing](https://github.com/chewing/libchewing) >= 0.4.0
*   Qt = 5
*   Editor with [EditorConfig](http://editorconfig.org/) support
*   [lcov](http://ltp.sourceforge.net/coverage/lcov.php) for coverage testing

## Install Requirements
* Ubuntu
    * `sudo apt-get install libchewing3-dev libqt5webkit5-dev cmake qttools5-dev-tools`

## Install from souce
```
$ git clone https://github.com/chewing/chewing-editor.git
$ cd chewing-editor
$ cmake .
$ make
```

## Unit test
```
./run_test

[==========] Running 17 tests from 5 test cases.
[----------] Global test environment set-up.
[----------] 3 tests from TestChewingExporter
[ RUN      ] TestChewingExporter.WriteNoUserphrase
[       OK ] TestChewingExporter.WriteNoUserphrase (1 ms)
[ RUN      ] TestChewingExporter.WriteOneUserphrase
[       OK ] TestChewingExporter.WriteOneUserphrase (0 ms)
...
[ RUN      ] TestChewingImporter.PathError
[       OK ] TestChewingImporter.PathError (0 ms)
[----------] 3 tests from TestChewingImporter (2 ms total)

[----------] Global test environment tear-down
[==========] 17 tests from 5 test cases ran. (8 ms total)
[  PASSED  ] 17 tests.
```