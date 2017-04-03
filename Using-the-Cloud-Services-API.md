# Cloud Services Overview

When implementing an integration you will need to implement the CloudService class, re-implementing a number of core methods. In this wiki we are going to walk through the main methods and concepts you will need to re-implement. For an example of a real service, you should examine the Today's Plan implementation in [TodaysPlan.h](https://github.com/GoldenCheetah/GoldenCheetah/blob/master/src/Cloud/TodaysPlan.h) and [TodaysPlan.cpp](https://github.com/GoldenCheetah/GoldenCheetah/blob/master/src/Cloud/TodaysPlan.cpp).

## CloudService API

Before we start, lets just introduce the CloudService class. The header [CloudService.h](https://github.com/GoldenCheetah/GoldenCheetah/blob/master/src/Cloud/CloudService.h) defines the base class you will need to re-implement.

It has a number of methods you will need to implement that describe your web-services, the capabilities they have and the configuration they need.

### Service Descriptions

We need to describe the service by giving it a name, description and logo.

```
virtual QString name() const
virtual QString description() const { return ""; }
virtual QImage logo() const = 0;
```

When re-implementing the name should be short and not require translation. Typically it will be the main part of the website URL, examples like "Strava", "Today's Plan", "Polar Flow". Avoid long names as this is used to uniquely identify the service.

The description should be a short snappy tag-line, since it is used when listing services. Examples include "The smart cycling training site.", "The training social network site".

The image returned should be as hi-resolution as possible. Remember GC runs on platforms with 4k and 5k screens so the images should be large enough to render well on such hi-dpi screens. GC manages scaling down to smaller screens so you just need to provide the image. Please make sure the alpha (transparency) channel is set so the image can be rendered with a transparent background.

You will need to add the image to the ```src/Resources/images/services``` folder as a ```PNG``` file. It will also need to be added to the ```src/Resources/application.qrc``` file to ensure it is embedded within the binary when GC is built.

### Service Type

We currently support syncing with services that provide Activity data and Measures data. Activities are workout recordings that contain sample-by-sample data, whilst Measures are things like weight, body-fat, HRV. Activity based sites will be integrated with the syncing processes at startup, import or manually by users. Measures sites will need to update code separately (see Measures code updates below).

```
virtual int type() { return Activities; }
```

The default implementation will set the type to ```CloudService::Activities```, so you don't need to implement in this case. If your service provides Measures you will. It is possible to support both, in this case you would reimplement, with:

```
virtual int type() { return Activities | Measures; }
```

### Service Capabilities

We will work with sites that offer lots of different services; some offer upload only, some will let you download, and some will let you query what's there as well as upload and download. When you implement you will need to define the capabilities of the service by re-implementing the capabilities method.

```
virtual int capabilities() const { return OAuth | Upload | Download | Query; }
```

The default implementation will define a typical service; it supports OAuth authentication, and provides Upload, Download and Query operations. If your service differs, you will need to reimplement. There are a few capabilities you can use:

* OAuth - The service can authenticate using an OAuth token, which will need to be authorised via the [OAuth authentication process](https://oauth.net/2/). Note that you will need to update OauthDialog to support your process flow. This is documented below in the section OAuthDialog.
* UserPass - The service authenticates using a simple user and password scheme.
* Upload - The service allows users to upload activities or measures.
* Download - The service allows users to download activities or measures.
* Query - The service allows users to query what activities or measures are available and stored on the site.

