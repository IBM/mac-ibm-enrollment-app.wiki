Text labels are abstracted to stored properties in Constants swift files with file names equated to purpose or where the values are used.

For the purposes of this guide, I will be using dot notation to equate to the traversing of a structure.

![struct_example](https://github.com/IBM/mac-ibm-enrollment-app/blob/master/images/wiki/labels/structure_example.png)

For example, if we wanted to access / reference the message string value associated with the Cancel Alert sheet, we would use `AlertText.RegistrationCancelAlert.message`. Changing the text associated with this variable found in AlertConstants.swift will be applied the the controller associated with the alert:

![cancelAlert](https://github.com/IBM/mac-ibm-enrollment-app/blob/master/images/wiki/labels/cancelAlert.png)