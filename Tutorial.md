# Overview

This is a tutorial for Google Flutter. Google Flutter can be used on VSCode, IntelliJ, or Android Studio; however, this tutorial will cover Android Studio.

## What is Google Flutter?

According to the flutter.dev website, Google Flutter is for building apps that can run on Android, iOS, desktop, or the web, all from the same program. These apps are natively compiled within either Android Studio, IntelliJ, or VSCode. The code is written in .dart files

## Demo App

The app written to demonstrate these features is a random number generator. The app is in this github repository and a link can be found [here](https://github.com/abbybowerman/CIS357-Google-Flutter-Project). It takes a low input and a high input in text boxes and then calculates a random number when the button is clicked.   
   
Screenshot of the app:   
[[https://github.com/abbybowerman/CIS357-Google-Flutter-Project/blob/main/Tutorial/Images/App.PNG]]

# Getting Started

This will show how to download Google Flutter on your computer. There is a step-by-step tutorial that is on the Google Flutter website linked [here](https://flutter.dev/docs/get-started/install). Each step on the website is described below.

### Install

Select the operating system of your computer and follow the instructions.

### Set up an editor

If you don't have Android Studio installed, you can install the latest version [here](https://developer.android.com/studio).

Once you have Android Studio installed, you need to install the Flutter and Dart plugins in Android Studio.
To do that, click the Configure and then Plugins on the main screen:   
[[https://github.com/abbybowerman/CIS357-Google-Flutter-Project/blob/main/Tutorial/Images/HomeToPlugin.png]]   

Alternatively, if you already have a project open you can access it by going to File > Settings > Plugins:   
[[https://github.com/abbybowerman/CIS357-Google-Flutter-Project/blob/main/Tutorial/Images/FileScreen.png]]   
[[https://github.com/abbybowerman/CIS357-Google-Flutter-Project/blob/main/Tutorial/Images/PluginInProject.PNG]]   

After doing that you should see Plugins appear when you select the Marketplace tab.

If you don't, you may need to turn on Auto-detect proxy settings.
To do this, go to the settings gear and click HTTP Proxy Settings...   
[[https://github.com/abbybowerman/CIS357-Google-Flutter-Project/blob/main/Tutorial/Images/ProxySettings.png]]  

Then select Auto-detect proxy settings, check the checkbox, and put this link in the text box: https://plugins.jetbrains.com/   
[[https://github.com/abbybowerman/CIS357-Google-Flutter-Project/blob/main/Tutorial/Images/AutoDetect.PNG]]   
Then click OK.

To find Flutter in the Marketplace, type it in the search bar and select it from the side menu.
Click Install. When it prompts, click Install to install Dart as well and then follow the instructions.

### More

Flutter should now be installed on your computer along with the plugin for Android Studio. If you want to test Flutter or gain more familiarity with it, you can follow the [Test Drive](https://flutter.dev/docs/get-started/test-drive) and [Write Your First App](https://flutter.dev/docs/get-started/codelab) tutorials on the Flutter page using the links provided.

# Step by step instructions

## Make sure Project SDK is set
One of the first things you will want to do is check to make sure that the Project SDK is set so that it can be run on an emulator.  
To do this, click the project structure button and the top:  
[[https://github.com/abbybowerman/CIS357-Google-Flutter-Project/blob/main/Tutorial/Images/ProjectSDKButton.PNG]]   
Then, make sure an SDK is selected:   
[[https://github.com/abbybowerman/CIS357-Google-Flutter-Project/blob/main/Tutorial/Images/ProjectSDK.PNG]]   

## Create a layout
The code for the entire layout is this:    
[[https://github.com/abbybowerman/CIS357-Google-Flutter-Project/blob/main/Tutorial/Images/LayoutPart1.PNG]]   
[[https://github.com/abbybowerman/CIS357-Google-Flutter-Project/blob/main/Tutorial/Images/LayoutPart2.PNG]]   
This is under the Widget build (BuildContext context){} method.   
It's put into a column, which is center aligned.   
Other elements:
* children is everything that goes within the column
* Text is similar to a TextView in Android Studio
* TextField is like the TextField in Android Studio
* A FlatButton is a button   
   
More about the TextFields:   
* The controller is what allows the text in the text field to be accessed in another function
* The Padding can be added after the TextField is created by clicking on TextFiled, pressing Alt + Enter (Option + Return on Mac) and selecting 'wrap in padding'   

## Add logic for the button
First, import 'dart:math' to generate random numbers:   
[[https://github.com/abbybowerman/CIS357-Google-Flutter-Project/blob/main/Tutorial/Images/Import.PNG]]    
Next, add the controllers from the text fields so the values can be grabbed:   
[[https://github.com/abbybowerman/CIS357-Google-Flutter-Project/blob/main/Tutorial/Images/Controllers.PNG]]    
Next, create a random number function:   
[[https://github.com/abbybowerman/CIS357-Google-Flutter-Project/blob/main/Tutorial/Images/RandomFunction.PNG]]    
The comments should help explain but here's a rundown:   
* First create a new instance of Random()   
* Grab the string values from the low and high text fields using the controllers   
* Convert the string values to int values and put it in a try block   
* Compute the result from random   
* Set that result to a string   
* Otherwise, if non-numeric values are entered, catch a FormatException   

## Change title and theme
To do this, you will need to change certain aspects under Widget build(BuildContext context) function.   
[[https://github.com/abbybowerman/CIS357-Google-Flutter-Project/blob/main/Tutorial/Images/ChangeThemeColor.PNG]]   
Further explanation:   
title is the name of the app   
primarySwatch changes the theme color   
the title attribute in home: MyHomePage is the name that's displayed on the top of the screen  


## Hot reload
If you've made changes to the app while it's running, you can click this button:   
[[https://github.com/abbybowerman/CIS357-Google-Flutter-Project/blob/main/Tutorial/Images/HotReload.PNG]]   
and the app will display with the new changes.

# Summary/Conclusions
This tutorial included how to download dart and flutter plugins in Android Studio, and some basic coding syntax for the .dart files to create a random number generator app.

## Alternatives to Google Flutter
There are some alternatives to Google Flutter such as Xamarin and React Native both of which are used to write mobile and web apps from one codebase.   
Xamarin is run in Visual Studio and uses code written in C#.   
React Native uses code written in JavaScript.   

## Conclusion
If you're interested, there are codelabs on the flutter.dev website for learning more about flutter linked [here](https://flutter.dev/docs/codelabs). Also, there are lots of tutorials on there to check out if you want to learn more.   
If you're reading this, you're probably on the Wiki in the github repo. However, if you need to get back to the main page it's right [here](https://github.com/abbybowerman/CIS357-Google-Flutter-Project).