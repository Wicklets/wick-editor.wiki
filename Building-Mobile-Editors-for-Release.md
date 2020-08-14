# This page is in Progress. Currently known ways to build the Wick Editor Mobile Apps.


## Common Errors:

1. "Conflicting Provisioning Profiles" (iOS)
This error may occur if the build release settings are incorrect. Check that the `platforms/ios/cordova/build-release.xconfig` files has the following properties set:

`CODE_SIGN_IDENTITY = iPhone Developer`
`CODE_SIGN_IDENTITY[sdk=iphoneos*] = iPhone Developer`

Note that this may be set to "Distribution" rather than "Developer".

Discussion Here :https://forum.ionicframework.com/t/ios-build-release-error-is-automatically-signed-for-development-but-a-conflicting-code-signing-identity-iphone-distribution-has-been-manually-specified/100633/7

## Helpful Resources

[Cordova iOS App from Setup to Deployment](https://www.freecodecamp.org/news/cordova-ios-application-development-setup-to-deployment/)
