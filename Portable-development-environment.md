In order to develop Huggle on Windows, you need to download massive amount of 3rd party libraries as well as Visual Studio community edition 2015. Therefore, having a VirtualBox with Linux that has everything, including IDE preinstalled and preconfigured, so that student can just download it, and run in VirtualBox and start working on Huggle straight away, is probably easier option for them.

A portable VirtualBox image of Ubuntu, that is completely prepared for Huggle development, has been created. New developers who struggle to set up their development environment will be able to compile Huggle and to start contributing (which really is hard when you can't compile it).

Because both MacOS and Windows are proprietary it's been decided to use Linux. This image contain preinstalled Ubuntu, stripped of unneeded stuff, which has all that you need in order to develop Huggle. The target image is ~3GB of size.

So, if you are having troubles setting up the environment to build Huggle, you can instead download our preinstalled VM with Ubuntu that is preconfigured for Huggle development.

This way you can jump into development really fast.

# Download

You can download the VM image from one of these links

* http://download.wmflabs.org/huggle.ova ([alternate](https://tools-static.wmflabs.org/huggle/huggle.ova)) (USA)
* http://petr.insw.cz/huggle/huggle.ova (EU)

The image has about 3GB in size.

# Setup
You need a VirtualBox in order to launch this, you can download it for free here: https://www.virtualbox.org/

Once it's installed, just click `File` -> `Import` appliance and import the .ova file, then you can start the VM. Once the VM is booted up, you can simply just start the _QtCreator_ (in side bar) and Huggle will be in list of lasts open projects.

Clicking it will open an IDE which is ready to compile and run Huggle.

# Sending your changes to us
First of all, fork this Huggle repository - it's on Github from your web browser, at http://github.com/huggle/huggle3-qt-lx. Logged into Github, just press `Fork` on the to right of the repository page.

Once you have it forked on your Github profile, then you can use git to create a new branch and upload it to your fork. There is git preinstalled, so all you need to do is open a terminal (it's in side bar) and navigate to Huggle repository (use these commands):

```
# better is to create a backup
cp -r ~/Documents/huggle3-qt-lx ~/Documents/backup_`date +%Y%m%d%H%M%S`
cd ~/Documents/huggle3-qt-lx
# Now, this will open a simple editor
gedit .git/config
```

In text editor, replace this part of text:

```
[remote "origin"]
    url = https://github.com/huggle/huggle3-qt-lx
```

With this, where obviously username is yours ;)

```
[remote "origin"]
    url = https://github.com/<your username>/huggle3-qt-lx
```

Then execute these commands:

```
# Set up git first, don't forget to change these values
git config --global user.name "Your username"
git config --global user.email "your@email"
git checkout -b short_name_of_your_change
# If you know how to use git, just add all files you changed, otherwise do:
git commit -a -m "Short description of your change"
git push origin short_name_of_your_change
```

That should send the branch to your fork of Huggle's repo, then if you open it on GitHub, you should see `Send a pull request` button, just press it, and we will be able to review your change. Don't forget to add a explanation of your change, and a link to the task on phabricator if it exists.

# Related tracking tasks :

* [Huggle development environment - portable virtual box](https://phabricator.wikimedia.org/T177145)
* [Put Huggle setup files into Vagrant](https://phabricator.wikimedia.org/T178141)