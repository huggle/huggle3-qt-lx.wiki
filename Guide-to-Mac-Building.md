1. Make sure you have the latest version of Qt 4.8 from http://qt-project.org/downloads. Don't use the Qt from MacPorts/Homebrew

2. Open Terminal:

$ mkdir ~/tmp

$ cd ~/tmp

$ tar -xzf ~/Downloads/qt-everywhere-opensource-src-<latest stable>.tar.gz 

3. cd into the newly created folder with the extracted Qt source in.

4. ./configure -framework -release -opensource -webkit -prefix $PWD
Note: This takes a while!

5. make -j3 sub-src
NOTE: DO NOT "make install"

6. Now we need to add to PATH so run:
export PATH=~/tmp/QtFolderHere/bin/:$PATH

7. cd to tools/macdeployqt

8. qmake -spec macx-g++ && make && make install

9. cd to the Huggle source file location you downloaded and enter the "huggle" folder

10. qmake -spec macx-g++ -config release && make

11. Find the new Huggle.app in the folder (maybe in the "bin" folder, or another)

12. Run: macdeployqt Huggle.app -verbose=2 -dmg

13. DONE, you have a nice DMG with Huggle.app inside it, all packaged with Qt.