# Cloud Services Tutorial

When implementing an integration you will need to implement the CloudService class, re-implementing a number of core methods. In this tutorial we are going to walk through the implementation of Today's Plan to get a sense of how it works.

## CloudService API

Before we start, lets just introduce the CloudService class. The header [CloudService.h](https://github.com/GoldenCheetah/GoldenCheetah/blob/master/src/Cloud/CloudService.h) defines the base class you will need to re-implement.

It has a number of methods you will need to implement that describe your web-services, the capabilities they have and the configuration they need.

### Service Definition

We need to describe the service by giving it a name, description and logo.

```
virtual QString name() const
virtual QString description() const { return ""; }
virtual QImage logo() const = 0;
```
