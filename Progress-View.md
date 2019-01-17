Stored values for the Registration Progress Child VC are found in `AnimatedGIFProgressChildVCConstants.swift`.

![registrationProgressImage](https://github.com/IBM/mac-ibm-enrollment-app/blob/master/images/wiki/labels/progression/registrationProgression.png)

1) The Animated gif image files are located in the root of the project directory (not the asset catalog). The application references those by file name located in `AnimatedGIFProgressChildVC_Constants.AnimatedProgressGIF.` with a light and dark mode respectfully.

![registrationProgressImage](https://github.com/IBM/mac-ibm-enrollment-app/blob/master/images/wiki/labels/progression/registrationGifPath.png)

_The image above illustrates the placement of the .gif files in the Views directory outside of the Asset catalog (Assets.xcassets) pertaining to the Enrollment application's source code._

2) The text displayed on the screen rotates out after a set period of time, displaying that the moment two string values. These values are stored in `AnimatedGIFProgressChildVC_Constants.RegistrationProgress` with stateOne and stateTwo respectfully.