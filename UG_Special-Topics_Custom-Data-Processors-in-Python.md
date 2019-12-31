# Custom Data Processors in Python

The ability to create custom data processors in Python, called Python fixes, is a new GoldenCheetah v3.5 feature accessible via Edit > Python fixes menu:

![Python Fixes Menu](https://raw.githubusercontent.com/GoldenCheetah/GoldenCheetah/master/doc/wiki/PythonFixesMenu.png)

This menu item is automatically available when Python embedding is enabled in GoldenCheetah v3.5, see [Working with Python](https://github.com/GoldenCheetah/GoldenCheetah/wiki/UG_Special-Topics_Working-with-Python) for details.

It allows to run existing custom data processors (Fix Missing Initial Temperature and Add Weather Data, in this example). to manage existing custom data processors (edit and delete) and to create new custom data processors in Python.

## Running Existing Python Fixes

Existing Python fixes can be executed directly from Edit > Python Fixes menu and they behave like builtin Data Processors: they are able to add, modify and delete standard or XData series for the currently selected activity in Activities View.

These changes are subject to Undo/Redo in Editor until they are made permanent via Save or discarded via Revert to Saved Version or Exit without saving.

## Managing Existing Python Fixes

Edit > Python fixes > Manage Python Fixes menu allows to see existing custom data processors, and select one to edit or delete:

![Manage Python Fixes](https://raw.githubusercontent.com/GoldenCheetah/GoldenCheetah/master/doc/wiki/PythonFixesManage.png)

Editing a Python Fix is similar to creating a new one but prefilled with the name and script for the selected Python Fix.

## Creating New Python Fixes

The following dialog window allows to create a new Python Fix (or edit an existing one) editing the name and script on the upper left panel, and test its behaviour on the selected activity, which is shown in the Editor on the right panel. Script output is shown in the lower left panel, which behaves like an standard Python interpreter REPL.

This is handy since it allows to preview the data, both standard and XData, run the data processor using Run button and immediately see the script effects on the selected activity, undo them if needed and run again, until you are satisfied enough to save and close to create a new Python Fix (or edit an existing one) with the provided name and script.

![Create and Edit Python Fixes](https://raw.githubusercontent.com/GoldenCheetah/GoldenCheetah/master/doc/wiki/PythonFixesEdit.png)

To access activity data the Python script uses the [GC activity API](https://github.com/GoldenCheetah/GoldenCheetah/wiki/UG_Special-Topics_Working-with-Python#activity), which in the context of a custom data processor is augmented with the ability to modify the objects returned by GC.series  and GC.xdataSeries by assignment to object[index], as shown in the example, since they implement [\_\_setitem__](https://docs.python.org/3/reference/datamodel.html#object.__setitem__).

Additionally the objects returned by xdataSeries support append and remove methods, and the Python-API was extended with the following methods available for custom data processors:

* `GC.deleteActivitySample(index, activity)` to delete standard data rows
* `GC.deleteSeries(type, activity)` to delete standard data columns
* `GC.postProcess(processor)` to execute a data processor (python or builtin)
* `GC.createXDataSeries(xdata, series, unit)` to create a new XData series

All of them return True or False to indicate success or failure.