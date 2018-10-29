# SNMP Server Management
[SNMP Settings -- InVision Mockups ](https://ibm.invisionapp.com/share/7FNYCEZHU6B#/318873185_SNMP_Default)

System Admins need to manage the connection to the SNMP server/s -- add, edit, remove, test connection.
* **Add manager button**: adds another set of fields for SNMP server (both manager server and port)
* **Remove button**: removes the set of fields both manager server and port (last set of fields cannot be removed)
* **Test button**: validates the Manager Host Name or IP Address connection only (not port field)
    * Field validation error if the field is left empty
    * Field validation error if the format is incorrect
* **Cancel button**: causes changes to not be saved
* **Save Settings button**: causes fields to be validated, and changes to be saved if there are no validation errors 
    * Manager server field validation error if there's a connection problem or invalid format
    * Port field validation error if the port's value isn't between 0 to 65,535.
    * Field validation error if either field is left empty while the other is filled in
    * If both fields are left empty and user saves settings, fields will not persist on the page.
    * Attempts to leave page without saving edits will cause a confirmation message to appear stating changes will not be saved if the action continues
    * Toast notification appears when save is completed without validation errors

_Contributors: Alissa Lee (IBM UX Design), Gunnar Mills (IBM Front-End Dev), Ratan Gupta (IBM Engineering)_



# LDAP - Server Management
[LDAP Settings - InVision Mockups](https://ibm.invisionapp.com/share/7FNYCEZHU6B#/318878221_LDAP_FTU)

System Admins need to add and remove Role Groups of users (as defined by the LDAP server) who can access the BMC through the LDAP server, and modify their privileges.
* **Add role group button**: add an LDAP server's role group (created using the LDAP server) to the list of people that can access the BMC, and assign a set of pre-defined privileges to that group
* **Modify role group button**: modify the pre-defined privileges assigned to that group
    * Becomes enabled when a group's checkbox is selected in the table
* **Delete role group button**: remove an LDAP server's role group (created using the LDAP server) from the list of people that can access the BMC 
    * Becomes enabled when a group's checkbox is selected in the table

System Admins need to manage the communication configuration for authenticated between the BMC and LDAP servers.
*** Disable LDAP authentication checkbox**: when enabled, stops communication for authenticated between the BMC and LDAP servers; only locally configured users could log in to the BMC
* **Show / Hide toggle**: causes the field's value to display as text (Show) or asterisks (Hide)
* **Cancel button**: causes changes to not be saved
* **Save Settings button**: causes fields to be validated and changes to be saved 
    * Server URI, Bind DN and Base DN field validation error for invalid formats
    * Bind DN Password field validation error for incorrect/invalid password
    * Attempts to leave page without saving edits will cause a confirmation message to appear stating changes will not be saved if the action continues
    * Toast notification appears when save is completed without validation errors

System Admins need to understand which certificates are being used for authentication, and should be able to quickly go to the appropriate panel to change them.
* **3 file download options**: CA certificate file, client certificate file, SSL certificate file
* **Manage Certificates button**: causes the **SSL Certification** panel to display

_Contributors: Alissa Lee (IBM UX Design), Becca Shaw (IBM Front-End Dev), Tom Joseph (IBM Engineering)_



# LDAP - SSL Certificate Generation and Uploads
[SSL Certificate -- InVision Mockups](https://ibm.invisionapp.com/share/7FNYCEZHU6B#/318878222_LDAP_Manage_Groups)

System Admins need to manage the SSL certificate  that are being used for communication authentication between the LDAP server and BMC server; and keep track of their expiration dates.
* **Remove button**: removes the certificate file from the configuration
    * **Current file** value changes to None
    * **Valid from** and **Valid until** values change to an em-dash
* **Choose file button**: causes a browser-default file dialog to appear; when the dialog closes the number of files selected appears next to the button, and a file progress indicator displays for each file below it  
    * indeterminate progress icon animates until the file _____ is complete
    * a remove "x" icon appears when the file _____s successfully
    * **X icon** causes the file to be removed from the list of files ready to be uploaded
* **Upload file button**: causes the file/s to be upload to the BMC server, and for an upload progress indicator to replace each file progress indicator 
    * indeterminate progress icon animates until the file upload is complete
    * the upload progress indicator disappears and the file name value is displayed next to **Current File label** when the file is uploaded successfully
    * the upload progress indicator is replaced by the file upload indicator with a validation error (error icon, red outline and error icon) when the file upload fails for any reason
* There are 3 types of certificates: 
    * CA certificate (required)
    * Client certificate (optional)
    * SSL certificate (optional)

_Contributors: Alissa Lee (IBM UX Design), Becca Shaw (IBM Front-End Dev), Jayanth Othayoth (IBM Engineering)_



# LDAP - Local Account User Management
_Contributors: Intel team (ist names here)_



# Virtual Media and Firmware

_Contributors: Jandra Aranguren (IBM UX Design), Gunnar Mills (IBM Front-End Dev)_



# IP KVM

_Contributors: Jandra Aranguren (IBM UX Design), Gunnar Mills (IBM Front-End Dev)_



# Remote Logging - Manage Server

_Contributors: TBD (IBM UX Design), TBD (IBM Front-End Dev), TBD (IBM Engineering)_
