Prerequisities
* Download Qt5
* Download OpenSSL and Visual C++ Redistributables from https://slproweb.com/products/Win32OpenSSL.html
* Enable powershell (run Set-ExecutionPolicy unrestricted as administrator in power shell)
* Execute huggle/configure.ps1 in powershell (from folder huggle)

Note in case you don't have power shell you need to do these 2 steps before you can build Huggle:

* Create empty version.txt in folder huggle
* Copy definitions_prod.hpp to definitions.hpp

Visual Studio
=================
* Install cmake
* Run cmake and configure and generate with -DHUGGLE_EXT=true -DQT5_BUILD=true (file huggle/CMakeLists.txt)
* Open generated huggle.sln file in Visual Studio
* Build whole solution

Note: sometimes MOC fails, so you may need to keep restarting build until it finishes, this is a Qt bug


Qt creator
=================

* Download QT Creator from http://qt-project.org/downloads
* Open huggle.pro and hit build

Note, if there is no huggle.pro you can copy huggle.orig to huggle.pro and then use that instead


