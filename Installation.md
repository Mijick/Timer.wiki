> **Podążaj za białym królikiem.**

## Installation

### Swift Package Manager
1. Select File ⭢ Add Package Dependencies. Enter `https://github.com/Mijick/Timer.git` in the "Choose Package Repository" dialog.
2. In the next page, specify the version resolving rule as "Up to Next Major" with `2.0.0` as its earliest version.
3. After Xcode checking out the source and resolving the version, you can choose the `MijickTimer` framework and add it to your app target.
<img alt="screenshot" src="https://github.com/user-attachments/assets/eb2c8e8a-221b-4cff-bf4a-64284b1db3e8" />

### CocoaPods
[CocoaPods](http://cocoapods.org/) is a dependency manager for Swift and Objective-C Cocoa projects. You can install it with the following command:

``` bash
$ sudo gem install cocoapods
```

Once installed, specify `MijickPopups` to a target in your Podfile:
``` Ruby
source 'https://github.com/CocoaPods/Specs.git'
platform :ios, '12.0'
use_frameworks!

target 'MyApp' do
  # your other pod
  # ...
  pod 'MijickTimer', '~> 2.0.0'
end
```

Then, run the following command:

``` bash
$ pod install
```

After installation, use the newly generated Xcode project file with the `.xcworkspace` extension.