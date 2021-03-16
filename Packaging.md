### What you will need
1)  An Apple ID with Developer access. If you do not have an Apple ID:
    1)  You can [create one here](https://appleid.apple.com/account?appId=632&returnUrl=https%3A%2F%2Fdeveloper.apple.com%2Faccount%2F).
    2)  With your Apple ID created, visit [developer.apple.com](https://developer.apple.com/)
    3)  Click the Account link at the top of the page
    4)  Authenticate with your Apple ID and agree to the terms and conditions

2)  A copy of PackageMaker : 
    1)  Visit [More Downloads for Apple Developers](https://developer.apple.com/downloads)
    2)  You will need to authenticate with your Apple Developer ID credentials
    3)  Performa a search for PackageMaker
    4)  Download the latest copy of "Auxiliary Tools for XCode"
    5)  Open the downloaded DMG file and copy PackageMaker to the /Applications directory on your Mac

### Overview of the completed installer package
![](https://github.com/IBM/mac-ibm-enrollment-app/blob/main/images/wiki/packaging/packaging1.png)
Package contents:
   1) Enrollment application
   2) LaunchDaemon for the PrivilegedCommandsHelper
   3) PrivilegedCommandsHelper
   4) PostInstall script

### Building the installer package with PackageMaker
#### Preparing the package contents
##### We need to change the ownership and permissions for the PrivilegedHelperTool and LaunchDaemon before adding them to the package project. We can use the Terminal.app (found in /Applications/Utilities/ on your Mac) to set the correct values. Replace /path/to/ with the path for each item. You can also drag and drop the file you are looking to set into the terminal to get the path.

##### PrivilegedHelperTool (com.ibm.cio.be.PrivilegedCommandsHelper)
1)  change the ownership for helper: `sudo chown root:wheel /path/to/com.ibm.cio.be.PrivilegedCommandsHelper`
2)  change the permissions for the helper: `sudo chmod 755 /path/to/com.ibm.cio.be.PrivilegedCommandsHelper`

##### LaunchDaemon (com.ibm.cio.be.PrivilegedCommandsHelper.plist`):
1)  retrieve a copy of the [launch daemon](https://github.com/IBM/mac-ibm-enrollment-app/blob/main/Scripts/com.ibm.cio.be.PrivilegedCommandsHelper.plist)
2)  change ownership of the property list file: `sudo chown root:wheel /path/to/com.ibm.cio.be.PrivilegedCommandsHelper.plist`
3)  change permissions of the property list file: `sudo chmod 644 /path/to/com.ibm.cio.be.PrivilegedCommandsHelper.plist`

##### PostInstall script
1)  retrieve a copy of the [post install script](https://github.com/IBM/mac-ibm-enrollment-app/blob/main/Scripts/postinstall.sh)
2)  add the execute flag permission to the script: `sudo chmod +x /path/to/postinstall`

#### Constructing the package
1)  Launch PackageMaker.app from /Applications
2)  Upon launch you will be required to provide an organization name in a reverse domain name style identifier format:
![](https://github.com/IBM/mac-ibm-enrollment-app/blob/main/images/wiki/packaging/packagingOrgName.png)
3)  Provide a name for the soon to be completed installer package under the configuration tab:
![](https://github.com/IBM/mac-ibm-enrollment-app/blob/main/images/wiki/packaging/packagingName.png)
4)  Drag and drop the compiled and signed build of the enrollment application into the Contents side bar of PackageMaker. In the Configuration tab, set the Destination path to /Applications:
![](https://github.com/IBM/mac-ibm-enrollment-app/blob/main/images/wiki/packaging/packagingEnrollmentDestination.png)
5)  In the Contents tab, click the button to Apply Recommendations to set the proper permissions:
![](https://github.com/IBM/mac-ibm-enrollment-app/blob/main/images/wiki/packaging/packagingEnrollmentPermissions.png)
6)  Drag and drop the compiled and signed build of the PrivilegedCommandsHelper into the Contents side bar of PackageMaker. In the Configuration tab, set the Destination path to /Library/PrivilegedHelperTools: 
![](https://github.com/IBM/mac-ibm-enrollment-app/blob/main/images/wiki/packaging/packagingHelperDestination.png)
    You should see that the permissions / ownership you set earlier are reflected in the Contents tab for the PrivilegedCommandsHelper:
![](https://github.com/IBM/mac-ibm-enrollment-app/blob/main/images/wiki/packaging/packagingHelperPermissions.png)
7)  Drag and drop the LaunchDaemon into the Contents side bar of PackageMaker. In the Configuration tab, set the Destination path to /Library/PrivilegedHelperTools: 
![](https://github.com/IBM/mac-ibm-enrollment-app/blob/main/images/wiki/packaging/packagingLaunchDDestination.png)
    You should see that the permissions / ownership you set earlier are reflected in the Contents tab for the LaunchDaemon:
![](https://github.com/IBM/mac-ibm-enrollment-app/blob/main/images/wiki/packaging/packagingLaunchDPermissions.png)
8)  Click the Scripts tab for the LaunchDaemon and drag and drop the PostInstall field. The path to the script should be displayed:
![](https://github.com/IBM/mac-ibm-enrollment-app/blob/main/images/wiki/packaging/packagingPostInstall.png)
9)  Click Build and save your package with a name:
![](https://github.com/IBM/mac-ibm-enrollment-app/blob/main/images/wiki/packaging/packagingBuildAndSave.png)