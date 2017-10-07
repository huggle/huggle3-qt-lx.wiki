If you are having troubles setting up the environment to build Huggle, you can instead download our preinstalled VM with Ubuntu that is preconfigured for Huggle development.

This way you can jump into development really fast.

# Download

You can download the VM from one of these links

* https://tools-static.wmflabs.org/huggle/huggle.ova (USA)
* http://petr.insw.cz/huggle/huggle.ova (EU)

The image has 3GB in size.

# Setup
You need a VirtualBox in order to launch this, you can download it for free here: https://www.virtualbox.org/

Once it's installed, just click File -> Import appliance and import the .ova file, then you can start the VM. Once the VM is booted up, you can simply just start the QtCreator (in side bar) and Huggle will be in list of lasts open projects.

Clicking it will open an IDE which is ready to compile and run Huggle.

# Sending your changes to us
First of all, fork this Huggle repository - it's on github http://github.com/huggle/huggle3-qt-lx, just press "fork", you need an account for that.

Once you have it forked on your github profile, then you can use git to create a new branch and upload it to your fork. There is git preinstalled, so all you need to do is open a terminal (it's in side bar) and navigate to huggle repository (use these commands):

```
# better safe than sorry
cp -r ~/Documents/huggle3-qt-lx ~/Documents/backup_`date +%Y%m%d%H%M%S`
cd ~/Documents/huggle3-qt-lx
# Now this will open editor
gedit .git/config
```

In text editor, replace this part of text

```
[remote "origin"]
    url = https://github.com/huggle/huggle3-qt-lx
```

With this:

```
[remote "origin"]
    url = https://github.com/<your username>/huggle3-qt-lx
```

Where obviously username is yours ;)

Then execute these commands:
```
# set up git first
# Change these values
git config --global user.name "Your username"
git config --global user.email "your@email"
git checkout -b short_name_of_your_change
# if you know how to use git, just add all files you changed, otherwise do:
git commit -a -m "Short description of your change"
git push origin short_name_of_your_change
```
That should send the branch to your fork of huggle's repo, then if you open it on GitHub, you should see "send a pull request" button, just press it, and we will be able to review your change.