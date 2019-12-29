# Custom Data Processors in Python

The ability to create custom data processors in Python, called Python fixes, is a new feature of GoldenCheetah v3.5 accessible via Edit > Python Fixes menu:

![Python Fixes Menu](https://raw.githubusercontent.com/GoldenCheetah/GoldenCheetah/master/doc/wiki/PythonFixesMenu.png)

This menu item is automatically available when Python embedding is enabled (see [Working with Python](https://github.com/GoldenCheetah/GoldenCheetah/wiki/UG_Special-Topics_Working-with-Python) for details).

It allows to run existing custom data processors (Fix Missing Initial Temperature and Add Weather Data in this example). to manage existing custom data processors (edit and delete) and to create new custom data processors in Python.

## Running Existing Python Fixes

Existing Python fixes can be executed directly from Edit > Python Fixes menu and they behave like builtin Data Processors: they are able to add, modify and delete standard or XData series for the currently selected activity in Activities View.

These changes are subject to Undo/Redo in Editor until they are made permanent via Save or discarded via Revert to Saved Version or Exit without saving.

## Managing Existing Python Fixes

![Manage Python Fixes](https://raw.githubusercontent.com/GoldenCheetah/GoldenCheetah/master/doc/wiki/PythonFixesManage.png)

## Creating New Python Fixes

![Create and Edit Python Fixes](https://raw.githubusercontent.com/GoldenCheetah/GoldenCheetah/master/doc/wiki/PythonFixesEdit.png)

