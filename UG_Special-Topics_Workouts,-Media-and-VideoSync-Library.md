Special Topics: Workouts, Media and VideoSync Library
***

Workouts, Video and VideoSync Library contents determine what you see in Workouts, Media and VideoSync panes of [Train View Sidebar](https://github.com/GoldenCheetah/GoldenCheetah/wiki/UG_Side-Bar_Train-view). In this document we describe how to setup the library and some usage recommendations.

The Library is composed of 2 parts:
* The collection of Workout, Media and VideoSync files
* The TrainDB database referencing the files above

Workout and VideoSync files can be copied to the Workout and VideoSync Library folder or referenced from its original ubication, while Media files are always referenced from their original location due to disk space considerations. TrainDB maps Workout, Media and VideoSync names to their location in the filesystem.

## Setting up your Workout, Media and VideoSync Library (WIP)

Workout and VideoSync Library folder location can be configured in [options > Train > Preferences](https://github.com/GoldenCheetah/GoldenCheetah/wiki/UG_Preferences_Training#preferences), which defaults to GoldenCheetah root, parallel to Athletes folders and TrainDB database file.

There are 6 methods to populate the Library:

1. Create a new Workout using Workout Editor - This allows to create ERG mode workouts in graphical and textual modes, using the Save/Save As button a file is generated in the selected format and automatically imported to the library. See [Workout Editor](https://github.com/GoldenCheetah/GoldenCheetah/wiki/UG_ChartTypes_Train#workout-editor) and [main site tutorials](http://www.goldencheetah.org/#section-tutorials) for more details.
1. Create a new Workout using Workout Wizard - This allows to create absolute/relative ERG mode workouts and slope mode workouts (gradient-distance) by segments and, in the last case, also from an existing activity (no lat/lon information is imported, only slope and distance). The generated file is automatically imported to the library too.
1. Download Workouts from ErgDB - This allows to select between the hundreds of workouts available from [ErgDB.org](ErgDB.org) website, downloaded files files are automatically imported to the library.
1. Download Workouts from Today's Plan - This allows to select from the workouts available for your Today's Plan user suscription, downloaded files files are automatically imported to the library.
1. Import Workout, Video and VideoSync files - This allows to import files to the library, any combination of files of supported formats is allowed, Workout and VideoSync files, but not Video files, are copied to the Library folder provided they are not already there, and all of them are referenced in the Library database. 
1. Scan Workout, Video and VideoSync files - This allows to setup a list of folders to be scanned for Workout, Video and VideoSync files, initially this list includes the Library folder and you can add other ones, after save all matching files are referenced in the Library, but they are not copied to the Library folder like Import does.

BACK: [Special Topics: Overview](https://github.com/GoldenCheetah/GoldenCheetah/wiki/UG_Special-Topics_Overview)  
BACK: [Table of contents](https://github.com/GoldenCheetah/GoldenCheetah/wiki/UG_Main-Page_Table-of-contents)