Adding an image to GC is still under development and is only available in version v3.7-dev or newer.
The DEV version of GC can be downloaded from https://www.goldencheetah.org/#section-download.

## 1. Make sure that the chart is available in the Activities view
- In version 3.7, the default layout in the General perspective for the `Activities view` now includes the **Images chart**.
This chart is only available when you start GC for the first time or when you are upgrading from an earlier version to v3.7 and choose `View > Reset Layout` in `Activities View`. 
> [!WARNING]
> [`Reset Layout`](https://github.com/GoldenCheetah/GoldenCheetah/wiki/UG_Menu-Bar_View) resets the chart layout for the respective view to the application defaults - which means that your changes and charts you have created for that view are overwritten with the defaults.
- Use an chart from the CloudDB. To do this, go to `View -> Download Diagram...` and open the dialog. At the top right is the search function with which you can search for the chart `images` and `photo_gallery` and download them.

## 2. Save image
In the `Sidebar`, select the activity in which you would like to save a image.
Use drag & drop to save an image in the activity. Python charts with activated webchart and under `Sidebar -> Activities` drag and drop does not work. In order for the saved image to be displayed, the chart must be reloaded manually after saving the image. To do this, switch from the chart that shows the images to another chart and then back.

[A short move to drag & drop](https://raw.githubusercontent.com/GoldenCheetah/GoldenCheetah/master/doc/wiki/ImagesImport.mp4)

***
# Maintain images

## 1. Add Field
Add an Field for image. Go to [`Menu Bar`](https://github.com/GoldenCheetah/GoldenCheetah/wiki/UG_General_UI-Layout-and-terminology)`-> Tools -> Options... -> `[`Data Fields`](https://github.com/GoldenCheetah/GoldenCheetah/wiki/UG_Preferences_Data-Fields) and add an Field with:
  
> Screen Tab = Images  
> Field = Images  
> Type = Textbox  
> Values, Summary, Interval and Expression are empty.

The picture shows what a field looks like when it is created.
![Adding Images Data Field](https://raw.githubusercontent.com/GoldenCheetah/GoldenCheetah/master/doc/wiki/ImagesDataField.png)

## 2. Display Saved Images of one Activity
All saved photos are displayed under `Charts Bar -> Details -> Images`.
The picture shows two saved images in the selected activity.
![Adding Images Data Field](https://raw.githubusercontent.com/GoldenCheetah/GoldenCheetah/master/doc/wiki/ImagesStorage.png)

## 3. Delete images from Activity.
In the `Sidebar`, select the activity in which you want to delete an image.
Under `Charts Bar -> Details -> Images`, delete the row of the image that is no longer required.
> [!NOTE]
> The images are no longer displayed in the GC, but they are still stored in athlete’s `media` folder.
