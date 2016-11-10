Here is a list of samples hosted on the [Cobaltians Samples Repository](https://github.com/Cobaltians-Samples)


# HelloWorld Sample

This sample contains only one page with a simple Cobalt pullToRefresh enabled.

| Name | Plugins enabled | iOS repository | Android repository | Web repository |
| ---- | ----------- | --------- | ---- | ---- |
| HelloWorld | none | [Samples-HelloWorld-iOS](https://github.com/Cobaltians-Samples/Samples-HelloWorld-iOS) | [Samples-HelloWorld-Android](https://github.com/Cobaltians-Samples/Samples-HelloWorld-Android) |[Samples-HelloWorld-Web](https://github.com/Cobaltians-Samples/Samples-HelloWorld-Web) |


# Catalog Sample

This sample contains a developper demonstration of all features and plugins available in [Cobaltians Plugins repository](Plugins-list).

| Name | Plugins enabled | iOS repository | Android repository | Web repository |
| ---- | ----------- | --------- | ---- | ---- |
| Catalog | none | [Samples-Catalog-iOS](https://github.com/Cobaltians-Samples/Samples-Catalog-iOS) | [Samples-Catalog-Android](https://github.com/Cobaltians-Samples/Samples-Catalog-Android) |[Samples-Catalog-Web](https://github.com/Cobaltians-Samples/Samples-Catalog-Web) |

This one can also be downloaded on the stores :

* [Cobalt Catalog - on Google Play](https://play.google.com/store/apps/details?id=org.cobaltians.catalog)
* [Cobalt Catalog - on the App Store](https://itunes.apple.com/us/app/catalog-cobalt/id992829591?mt=8)


# SideMenu Sample

This sample can be used as a starting block for an app with a side menu on the left.

| Name | Plugins enabled | iOS repository | Android repository | Web repository |
| ---- | ----------- | --------- | ---- | ---- |
| SideMenu | none | [Samples-SideMenu-iOS](https://github.com/Cobaltians-Samples/Samples-SideMenu-iOS) | [Samples-SideMenu-Android](https://github.com/Cobaltians-Samples/Samples-SideMenu-Android) |[Samples-SideMenu-Web](https://github.com/Cobaltians-Samples/Samples-SideMenu-Web) |


# Angular2 Sample

This sample can be used as a starting block for an app using Angular2. It shows you how it is possible to replace the Angular2 router by a native navigation.

| Name | Plugins enabled | iOS repository | Android repository | Web repository |
| ---- | ----------- | --------- | ---- | ---- |
| Angular2 | none | [Samples-Angular2-iOS](https://github.com/Cobaltians-Samples/Samples-Angular2-iOS) | [Samples-Angular2-Android](https://github.com/Cobaltians-Samples/Samples-Angular2-Android) |[Samples-Angular2-Web](https://github.com/Cobaltians-Samples/Samples-Angular2-Web) |

To run this sample, you'll have to install all dependencies Angular2 needs. 

* Follow the steps which are defined in the section below
* Browse to the folder created, then browse to the www/common folder.
* Run `npm-install` to install dependencies. A new `node_modules` folder was created.


#How to try them ?

All those samples can be used by the Cobalt CLI by specifying its name :

    cobaltians create myWonderfullApp [SampleName]
    
Or you can build them from sources, following a few steps :

* `git clone` the iOS or Android repository
* browse to the folder created.
* run `git submodule init` and `git submodule update` to retrieve the web folders and Cobalt dependencies

In both cases, open the project with XCode or Android Studio

 * Xcode : double click on the xcworkspace file if present or the xcodeproj otherwise
 * Android Studio : select "Import project (Eclipse ADT, Gradle, etc.)" and select the project folder.

And click the play button.

# More to come

We have more samples in our backlog including a Side Menu Sample, A kitten gallery sample.

Want another sample ? Contact us !


# Submit yours !

You have done a great sample and want to share it to the community for reviews, glory and enhancements?

Get in touch to submit yours on this list! As Cobalt is an Open Source framework under MIT license, keep in mind that your sample must be in MIT Licence or compatible!