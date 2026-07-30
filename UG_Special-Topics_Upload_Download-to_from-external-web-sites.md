Special Topics: Upload/Download to/from external web sites (Version 3.8)
****

## Configuration

The first step is to authorize and configure the service you want to use, GoldenCheetah allows connections to three classes of online services and you select which one in the first step of the Cloud Account Wizard, which is accessible via `Share->Add Account...` menu item and [Preferences / Athlete / Accounts (+/Edit)](https://github.com/GoldenCheetah/GoldenCheetah/wiki/UG_Preferences_Accounts):

![Cloud Add Account](https://raw.githubusercontent.com/GoldenCheetah/GoldenCheetah/master/doc/wiki/CloudAddAccount.png)

Most of the configuration is self-explanatory (like defining User/Password or authorizing), therefore additional info is only given for 'special cases' needing extra explanations.

### Configuration Example: Strava

Once you select the activity type, Activities in this case, the next panel allows to select the service provider from a list of supported services:

![Activity Services ](https://raw.githubusercontent.com/GoldenCheetah/GoldenCheetah/master/doc/wiki/CloudAddAccountActivities.png)

The next step is authorization, which may include to enter user and password directly or, in more advanced systems using OAuth2, to initiate an authorization dialogue:

![Strava Authorization start](https://raw.githubusercontent.com/GoldenCheetah/GoldenCheetah/master/doc/wiki/CloudOAuthStrava0.png)

Clicking the Authorize button will open a window provided by the service to identify and validate the user, in Strava case it looks like:

![Strava identification ](https://raw.githubusercontent.com/GoldenCheetah/GoldenCheetah/master/doc/wiki/CloudOAuthStrava1.png)

Update: Strava has added the ability to log in using email and one time codes (See [One Time Codes on Strava](https://support.strava.com/hc/en-us/articles/32040867673485-One-Time-Codes-on-Strava)), this is handy for coaches to authorize their athletes without passwords.

Once you login to Strava they will present an authorization window informing the permissions solicited by GoldenCheetah and giving you the option to authorize:

![Strava Authorization ](https://raw.githubusercontent.com/GoldenCheetah/GoldenCheetah/master/doc/wiki/CloudOAuthStrava2.png)

Once you confirm the authorization, a confirmation message box will be displayed:

![Authorization Success ](https://raw.githubusercontent.com/GoldenCheetah/GoldenCheetah/master/doc/wiki/CloudOAuthStrava3.png)

Closing the information message using Ok will return to the authorization panel, but now showing the newly acquired Authorization Token:

![Authorization Token](https://raw.githubusercontent.com/GoldenCheetah/GoldenCheetah/master/doc/wiki/CloudOAuthStrava4.png)

This completes the authorization process and the token will be used in future interactions with Strava.

The last step allows to configure the service, in this case it allows to select which existing metadata field in GoldenCheetah will be mapped to Strava activity name.  For some activity services it is possible to select automatic sync options:
* on GoldenCheetah startup
* on activity file import

![Strava configuration](https://raw.githubusercontent.com/GoldenCheetah/GoldenCheetah/master/doc/wiki/CloudOAuthStrava5.png)

It is possible to change this options following the same steps, but without the need to redo the authorization part since the token is preserved.

## Execution - Upload, Download and Sync

Most of the execution (Upload or Download) functions are self-explanatory.

**Note** Both upload and download are not implemented for all account types, e.g. RidewithGPS is upload only.
Placing the mouse over `Share->Upload—>` will list configured accounts with upload capability.
Placing the mouse over `Share->Synchronize->` will list configured accounts with additional options. 

### Activities 

Activities sync can happen automatically on GoldenCheetah startup and on file import if configured in Add Account, manually using Share > Sync menu or the Sync button on the sidebar and, to have more control about the process, using:

* `Share->Upload—>Strava`, to upload the current activity (one entry will be added to this menu for each service configured).

* `Share->Sync->Strava` (or any other configured service) will show a dialogue to guide the sync process with several options:

![Strava sync](https://raw.githubusercontent.com/GoldenCheetah/GoldenCheetah/master/doc/wiki/CloudSyncStrava.png)

### Measures

Download can be performed manually via the menu option `'Share->Get Measures...'`:

![Body Measurements Download](https://raw.githubusercontent.com/GoldenCheetah/GoldenCheetah/master/doc/wiki/BodyMeasurementsDownload.png)

where you can select the data source and the date range and if you wish to merge with existing data or to discard them. The imported data is used to update the local measures database.

### Tredict - An example of a cloud service with Activities sync and Measures/Workouts Download

**Treadict Authentication and Authorization:**

<img width="599" height="683" alt="tredict-cloud_wizard" src="https://github.com/user-attachments/assets/c4d30425-9781-4a72-8847-1f80ba949291" />

<img width="645" height="673" alt="gc-tredict-oauth_dialog" src="https://github.com/user-attachments/assets/51541ce2-651c-4b81-939c-cb00bd11b16e" />

<img width="648" height="672" alt="g-tredict-auth_success" src="https://github.com/user-attachments/assets/29d752a1-35a5-43af-b319-85748afd637b" />

**Activities sync:**

<img width="853" height="485" alt="gc-tredict-synclist" src="https://github.com/user-attachments/assets/9ec739d8-c8f5-429d-8326-eff321102ac5" />

**Measures download:**

<img width="443" height="471" alt="gc-tredict-measures" src="https://github.com/user-attachments/assets/7c279d60-bf49-41f8-95f8-d18d91d9edd6" />

<img width="799" height="683" alt="gc-tredict-measures_list" src="https://github.com/user-attachments/assets/e337e4bd-8b81-4d26-be2a-f08c81e85f80" />

**Workouts download:**

<img width="409" height="503" alt="gc-tredict-download_workouts" src="https://github.com/user-attachments/assets/78949dec-a5ad-457d-b29c-5403e322d873" />

<img width="974" height="501" alt="tredict-workout" src="https://github.com/user-attachments/assets/aa774a12-0a66-4373-924f-a354be5b15be" />

<img width="1203" height="539" alt="gc-workout" src="https://github.com/user-attachments/assets/16229f79-032f-4ebb-9f1a-cf9c838902fe" />



BACK: [Special Topics: Overview](https://github.com/GoldenCheetah/GoldenCheetah/wiki/UG_Special-Topics_Overview)  
BACK: [Table of contents](https://github.com/GoldenCheetah/GoldenCheetah/wiki/UG_Main-Page_Table-of-contents)