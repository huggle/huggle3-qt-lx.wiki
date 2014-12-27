# Simple version (brew one) recommended for newbies
1. Install xcode (it's huge, I know, but needed)
2. Install brew (http://brew.sh/)
3. Run: `brew install --verbose gcc` and `brew install cmake`
4. Download latest huggle source code, or you can `brew install git` and run `git clone http://github.com/huggle/huggle3-qt-lx`
5. Download and install Qt 4 from qt-project.org, it must be Qt4 not Qt5, that one is broken
6. Configure huggle by entering `cd huggle3-qt-lx/huggle` and running `./configure --qt4`
7. `cd huggle_release`
8. `make`

# Proper version (one we use for packaging)
_If you already have Qt, make sure it's in PATH (step 6) and skip to step 9._

0. Install XCode from the Mac App Store

1. Make sure you have the latest source version of Qt 4.8 from [the Qt downloads page](http://qt-project.org/downloads). _Don't use the Qt from MacPorts/Homebrew or the Mac Package from Qt._

2. Open Terminal and execute the following commands:

 ```
$ mkdir ~/tmp
$ cd ~/tmp
$ tar -xzf ~/Downloads/qtfilename.tar.gz 
```

3. `cd` into the newly created folder that contains the extracted Qt source.

4. In that directory, execute:

 ```
# Note: This takes a while!
$ ./configure -framework -release -opensource -webkit -prefix $PWD
```

5. Next, make Qt. DO NOT run `make install`, instead do:

 ```
$ make -j3 sub-src
```

6. Now we need to add it to our PATH so run:

 ```
# Substitute <qt folder> with the name of the directory from step 3
$ export PATH=~/tmp/<qt folder>/bin/:$PATH
```

7. `cd` to `tools/macdeployqt`

8. Run `qmake -spec macx-g++ && make && make install`

9. Now `cd` to the directory containing the Huggle source files you downloaded and enter the "huggle" folder.

10. If you have cmake you can run ./configure --qt4 if not, do this:
 
 ```
sh update.sh
cp definitions_prod.hpp definitions.hpp
```

11. Run `qmake -spec macx-g++ -config release && make`

12. Find the new `Huggle.app` in the folder (possibly in the "bin" folder, or another)

13. Run `macdeployqt Huggle.app -verbose=2 -dmg`

14. DONE! You will now find Huggle.dmg in the folder, this contains a Huggle.app which has been modified to have Qt packaged in.