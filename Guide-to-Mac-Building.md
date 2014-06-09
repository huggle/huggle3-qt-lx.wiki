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