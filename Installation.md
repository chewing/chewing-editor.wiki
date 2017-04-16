* Arch Linux: install from AUR: 
    * [Stable release](https://aur.archlinux.org/packages/chewing-editor/)
        * `#yaourt -S chewing-editor`
    * [Development](https://aur.archlinux.org/packages/chewing-editor-git/)
        * `#yaourt -S chewing-editor-git`
* Mageia: install via `urpmi chewing-editor` - available in cauldron, Mageia 6 and later.
* Ubuntu Linux, Lubuntu:
    * install from Ubuntu [APT repository](http://packages.ubuntu.com/search?keywords=chewing-editor) since Ubuntu 16.04 LTS (Xenial Xerus)
        * `# apt-get install chewing-editor`
    * install from PPA [ppa:chewing/chewing](https://launchpad.net/~chewing/+archive/ubuntu/chewing) as development build, which currently supports Ubuntu 13.10 ~ 14.04
        * `# add-apt-repository ppa:chewing/chewing`
        * `# apt-get update`
        * `# apt-get install chewing-editor`

## Error Solution
### `lrelease` No such file or directory
```
$ make
...
[ 45%] Built target prepare_lrelease
[ 46%] Generating ts/chewing-editor_en_US.qm
qtchooser: could not exec '/usr/lib/x86_64-linux-gnu/qt5/bin/lrelease': No such file or directory
CMakeFiles/lrelease.dir/build.make:61: recipe for target 'ts/chewing-editor_en_US.qm' failed
qtchooser: could not exec '/usr/lib/x86_64-linux-gnu/qt5/bin/lrelease': No such file or directory
make[2]: *** [ts/chewing-editor_en_US.qm] Error 1
CMakeFiles/Makefile2:306: recipe for target 'CMakeFiles/lrelease.dir/all' failed
make[1]: *** [CMakeFiles/lrelease.dir/all] Error 2
Makefile:160: recipe for target 'all' failed
make: *** [all] Error 2
```
> solution: `$ sudo apt-get install qttools5-dev-tools`