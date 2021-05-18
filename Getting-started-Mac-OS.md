## Installing dependencies
You will need Node, Watchman, the React Native command line interface, a JDK, and Android Studio.

While you can use any editor of your choice to develop your app, you will need to install Android Studio in order to set up the necessary tooling to build your React Native app for Android.

## Node & Watchman
We recommend installing Node and Watchman using [Homebrew](http://brew.sh/). Run the following commands in a Terminal after installing Homebrew:

    brew install node
    brew install watchman

If you have already installed Node on your system, make sure it is Node 12 or newer.

Watchman is a tool by Facebook for watching changes in the filesystem. It is highly recommended you install it for better performance.

## Xcode
The easiest way to install Xcode is via the Mac App Store. Installing Xcode will also install the iOS Simulator and all the necessary tools to build your iOS app.

If you have already installed Xcode on your system, make sure it is version 10 or newer.

## Command Line Tools
You will also need to install the Xcode Command Line Tools. Open Xcode, then choose "Preferences..." from the Xcode menu. Go to the Locations panel and install the tools by selecting the most recent version in the Command Line Tools dropdown.

![](https://reactnative.dev/assets/images/GettingStartedXcodeCommandLineTools-8259be8d3ab8575bec2b71988163c850.png)

Installing an iOS Simulator in Xcode#
To install a simulator, open Xcode > Preferences... and select the Components tab. Select a simulator with the corresponding version of iOS you wish to use.

## CocoaPods
CocoaPods is built with Ruby and it will be installable with the default Ruby available on macOS. You can use a Ruby Version manager, however we recommend that you use the standard Ruby available on macOS unless you know what you're doing.

Using the default Ruby install will require you to use sudo when installing gems. (This is only an issue for the duration of the gem installation, though.)

    sudo gem install cocoapods

# Download the APP source code from codecanyon.com. Extract to the Desktop or any location you like.

Right click to project folder (same folder with file index.js), then click Open Shell here.

<img width="840" alt="Screen Shot 2021-02-08 at 01 25 38" src="https://user-images.githubusercontent.com/63708869/107321551-51547580-6ad5-11eb-9188-0afab7b00f0a.png">

Now run this command:

`npm install`

It should take a while to finish (around 5 minutes).

Use any editor (such as Note editor, Notepad++), to open file engine\app\config\Global.js, and change your API URL:

`API_URL: 'https://musicengine.top/api',`

to 

`API_URL: 'https://yoursite.top/api',`

Build or assets by type this command in the PowerShell

`react-native bundle --platform android --dev false --entry-file index.js --bundle-output android/app/src/main/assets/index.android.bundle`

Then run
`react-native run-ios`

To start the app, or your can open project by xcode and build as normal app.

