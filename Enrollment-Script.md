This script updates the application plist with all the information required before first launch. 

In the Jamf Pro Server (JPS):
1)  Upload the example script into the JPS.
2)  Create a policy and attach the script to it.
3)  Either set this policy as the enrollment complete trigger and add other policies to it or create a custom event trigger and call it after you install the application.

You will need to update the enrollmentAppItems with the correct information per your application installs. 

There is sample code in the script to use the JPS API to pull the users name into the hrFirstName. If you are not using the API then you will need to populate that value with some other method.

[Example Script](https://github.com/IBM/mac-ibm-enrollment-app/blob/legacy-v1/scripts/enrollmentSample.py)