Introduction to python programming with huggle. This page describes how you can use python with huggle, it's intended for people with basic understanding of python. In order to use python in huggle, you need to compile it with python support.

**IMPORTANT: Support for python in Huggle is still in its cradle. The documentation is lacking, and if you want to use its python engine to full extent, you will need to read the source code, in order to see all available functions. These pages contain most information:**

* Python interface: https://github.com/huggle/huggle3-qt-lx/blob/master/documentation/huggle.py
* Source code of python engine: https://github.com/huggle/huggle3-qt-lx/blob/master/huggle/pythonengine.cpp
* Source code of python marshalling: https://github.com/huggle/huggle3-qt-lx/blob/master/huggle/Resources/Python/definitions.py

Please keep in mind that as local community of users strictly demanded python 3 or newer to be implemented into huggle, which isn't very well supported by many operating systems, precompiled huggle packages for linux, Windows and MacOS were not compiled with python support. If you are running huggle on these platforms, you have to download and install python3 development files and compile it yourself.

# Writing simple hello world extension

Huggle with python support contains API that can be used to call arbitrary C++ functions that are contained inside of huggle. These functions are all located in a namespace "huggle". Every extension can also contain "override" functions that serve as hooks to various events inside of huggle, the most simple hello world application could look like this:

```python
import huggle

def get_author():
    return "Petr Bena"
def get_version():
    return "1.0.0.0"
def get_description():
    return "This extension will say Hello world when you login to huggle"
def get_minimal_huggle_version():
    return "3.1.10"

def hook_main_window_is_loaded:
    huggle.log("Hello world!")
```

This will write "Hello world!" to huggle system log after successful login to huggle (when main window is loaded).

List of all huggle API's together with documentation is located here: https://github.com/huggle/huggle3-qt-lx/blob/master/documentation/huggle.py

List of all huggle hooks together with documentation is located here: https://github.com/huggle/huggle3-qt-lx/blob/master/documentation/python.md

# Marshalling data types

Huggle python library contains a number of special classes that are used in huggle code, you can find them here: todo

Huggle internal functions unfortunatelly can't pass instances of python classes as arguments. This is not yet supported by python C api's.

For this reason all C++ objects are turned into "hashes of hashes", special structures that consist of hash tables that either contain values or other hash tables that describe the C++ serialized object. You probably don't want to work with this and for that reason we have a special class called "Marshalling" inside of huggle namespace that handle marshalling of these serialized C++ classes into python classes.

For example:

```python
def hook_good_edit(edit):
    # edit is C++ serialized class, now we turn it into python class huggle.WikiEdit using this:
    e = huggle.Marshalling.mWikiEdit(edit)
    # e is now a python class
    huggle.warning_log(e.Page.PageName)
```

This marshalling class contains functions with same name as target python classes prefixed with m. For example if you wanted to marshall C++ WikiSite class into python, you would call huggle.Marshalling.mWikiSite(site)