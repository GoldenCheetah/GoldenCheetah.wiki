This function is still under development and is only available in version 3.7-dev or newer.
The DEV version of GC can be downloaded from https://www.goldencheetah.org/#section-download.

## 1. Download Diagram
To use this function, a chart must be downloaded from the CloudDB.
To do this, go to `View -> Download Diagram...` and open the dialog. At the top right is the search function with which you can search for the chart `images` and `photo_gallery` and download them.

## 2. Save image
In the `Sidebar`, select the activity in which you would like to save a photo.
Use drag & drop to save an image in the activity. Python charts with activated webchart and under `Sidebar -> Activities` drag and drop does not work. In order for the saved image to be displayed, the chart must be reloaded manually after saving the image. To do this, switch from the chart that shows the images to another chart and then back.


***
# Maintain images

## 1. Add Field
Add an Field for image. Go to [`Menu Bar`](https://github.com/GoldenCheetah/GoldenCheetah/wiki/UG_General_UI-Layout-and-terminology)`-> Tools -> Options... -> `[`Data Fields`](https://github.com/GoldenCheetah/GoldenCheetah/wiki/UG_Preferences_Data-Fields) and add an Field with:
  
> Screen Tab = Images  
> Field = Images  
> Type = Textbox  
> Values, Summary, Interval and Expression are empty.  


## 2. Display Saved Images of one Activity
All saved photos are displayed under `Charts Bar -> Details -> Images`.

## 3. Delete images from Activity.
In the `Sidebar`, select the activity in which you want to delete an image.
Under `Charts Bar -> Details -> Images`, delete the row of the image that is no longer required.
Note: The images are no longer displayed in the GC, but they are still stored in the location where they were saved.


