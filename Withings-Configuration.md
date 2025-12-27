## Withings Configuration

**Note: the following instructions are intended to help when building from source, not to access Withings from binary distributions with all services enabled, if you’re not a developer please see [Binary distributions](https://github.com/GoldenCheetah/GoldenCheetah/wiki/FAQ-GENERAL#where-can-i-download-the-installer-for-goldencheetah-)**

### Setting up an app

Go to [https://developer.withings.com/dashboard/](https://developer.withings.com/dashboard/) and select **Public Cloud**. On the next page, log in with your Withings credentials.

Next, you need to create a new application (click the button **Create an application** on the right).

* In the first step **1. Application creation**, select *Public API Integration*, accept the terms of use and click **next**.
* In the second step **2. Information**, add the following information

| Field | Value | Comment |
| ----- | ----- | ----- |
| Target Environment | Development | |
| Application Name | `GoldenCheetah` | Choose anything you think makes sense |
| Application Description | `GoldenCheetah Withings Sync.` | Choose anything you think makes sense |
| Registered URLs | `https://www.goldencheetah.org` | |
| Logo | ... | Add a logo, if you want to it |

Once you confirm the form, an info block *Your Application Information* appears, from which you have to copy the two secrets to access the Withings API from GoldenCheetah.

Copy the two secrets with the *copy* buttons and insert them into the file `gcconfig.pri`, which is located in the `src` directory of the repository. Append following lines to the file (note that `NOKIA` is *not* a typo):

`DEFINES += GC_NOKIA_CLIENT_ID=\\\"ClientID\\\"`

`DEFINES += GC_NOKIA_CLIENT_SECRET=\\\"Secret\\\"`

Substitute *ClientID* and *Secret* with the values copied from the info block. Note: You can copy the *ClientID* later from the Withings Developer Dashboard, but the *Secret* will no longer be available for copying. It needs to be renewed.

Rebuild GoldenCheetah and launch *Add Cloud Account* from the *Share* menu. Choose *Measures* as *Service Type* and *Withings* as *Account Type*. Hit the *Authorise* button and log in to your Withings account. You should see success message and the previous dialog (with the authorize button) should show a *Token*. On the next page, you should see a *Token*, a *Refresh Token* and two options for syncing (which are both set to false and cannot be changed). Conclude the process by hitting *Finish*.

You should now be able to obtain your measures by launching launch *Get Measures > Body* from the *Share* menu. In the opened dialog, select *Withings* from the option menu, choose the appropriate option from the following ones (e.g., "From date of last downloaded measurements to today"), and finally click "Download". The button should be grayed out for a blink, and you can close the dialog afterwards.

You can finally check the availability of the measures:

1. Select *athletes* from the left sidebar.
2. Click the gear icon of your athlete profile (top right corner).
3. Choose the tab *Measures*.

Your measures should be available in the list.
