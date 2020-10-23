## Versions

SwiftyPlayer supports from Swift 5.0.

## Installation

> This is the guide for SwiftyPlayer used in a UIKit app.

### CocoaPods

[CocoaPods](https://cocoapods.org/) is a dependency manager for Cocoa projects. You can install it with the following command:

``` shell
$ gem install cocoapods
```

To integrate SwiftyPlayer into your project using CocoaPods, specify it to a target in your `Podfile`:

``` ruby
source 'https://github.com/CocoaPods/Specs.git'
platform :ios, '10.0'
use_frameworks!

target 'MyApp' do
  # your other pod
  # ...
  pod 'SwiftyPlayer', '~> 1.0.0'
end
```

Then, run the following command:

``` shell
$ pod install 
```

You should open the `{Project}.xcworkspace` instead of the `{Project}.xcodeproj` after you installed anything from CocoaPods.

### Carthage

[Carthage](https://github.com/Carthage/Carthage) is a decentralized dependency manager for Cocoa application. To install the Carthage tool, you can use [Homebrew](http://brew.sh/).

``` shell
$ brew update
$ brew install carthage
```

To integrate SwiftyPlayer into your project using Carthage, specify it in your `Cartfile`.

```
github "shiwei93/SwiftyPlayer" ~> 1.0.0
```

Then, run the following command to build the SwiftyPlayer framework:

``` shell
$ carthage update SwiftyPlayer --platform iOS
```

At last, you need to set up your Xcode project manually to add the SwiftyPlayer framework:

 1. On your application targets` "General" settings tab, in the "Linked Frameworks and Libraries" section, drag and drop `SwiftyPlayer.framework` from the Carthage/Build folder on disk.
 2. On your application targets` "Build Phases" settings tab, click the "+" icon and choose "New Run Script Phase". Create a Run Script with the following content:

``` 
/usr/local/bin/carthage copy-frameworks 
```
 
 3. 

