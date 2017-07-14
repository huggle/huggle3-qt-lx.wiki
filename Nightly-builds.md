We have nightly builds provided by several providers:

# Linux - Canonical
This is a work in progress, in future we will use build.snapcraft.io to get a new snap for every single commit

# Windows - AppVeyor
Every single commit to master branch gets built by AppVeyor and uploaded to a FTP server hosted by insw.cz. These uploads contain only crucial Huggle components, not any 3rd libraries to save space and to avoid issues with licensing.

These builds are 64 bit. If you want to run this nightly build:

1) If you didn't do that yet, install huggle x64 in your PC, that will also install all packages you need to run it
2) Download nightly build from https://petr.insw.cz/huggle/nightly
3) Unzip it somewhere and start huggle.exe

