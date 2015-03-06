Introduction to python programming with huggle. This page describes how you can use python with huggle, it's intended for people with basic understanding of python. In order to use python in huggle, you need to compile it with python support.

# Writing simple hello world extension

Huggle with python support contains API that can be used to call arbitrary C++ functions that are contained inside of huggle, every extension is a python module that can contain "override" functions that serve as hooks to various events inside of huggle, the most simple hello world application could look like this:

```
import huggle

def get_author():
    return "Petr Bena";
def get_version():
    return "1.0.0.0";
def get_description():
    return "This extension will say Hello world when you login to huggle";
def get_minimal_huggle_version():
    return "3.1.10";

def hook_main_window_is_loaded:
    huggle.log("Hello world!")
```

This will write "Hello world!" to huggle system log after successful login to huggle (when main window is loaded).

List of all huggle API's together with documentation is located here: https://github.com/huggle/huggle3-qt-lx/blob/master/documentation/huggle.py

List of all huggle hooks together with documentation is located here: https://github.com/huggle/huggle3-qt-lx/blob/master/documentation/python.md