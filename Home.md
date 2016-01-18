# Android and iOS apps

## How to build the app binaries

- Prepare the sources
 - Run `grunt phonegap --force` in [the esviji project](https://github.com/esviji/esviji)
 - Commit and push the resulting sources tree to [the esviji-phonegap project](https://github.com/esviji/esviji-phonegap)
- Compile with PhoneGap Build
 - Go to [Adobe PhoneGap Build](https://build.phonegap.com/apps/1864078/builds)
 - Activate iOS and Android keys if necessary (once every hour)
 - Hit the `update code` button
 - Download both binaries

## How to publish to Apple App Store

- Upload the new `*.ipa` file to iTunes Connect with [Application Loader](https://developer.apple.com/library/ios/documentation/LanguagesUtilities/Conceptual/iTunesConnect_Guide/Chapters/UploadingBinariesforanApp.html#//apple_ref/doc/uid/TP40011225-CH38-SW1)


## How to publish to Google Play
