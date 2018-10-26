## SNMP Server Management
[SNMP Settings -- InVision Mockups ](https://ibm.invisionapp.com/share/7FNYCEZHU6B#/318873185_SNMP_Default)

System Admins need to manage the connection to the SNMP server/s -- add, edit, remove, test connection.
* **Add manager button**: adds another set of fields for SNMP server (both manager server and port)
* **Remove button**: removes the set of fields both manager server and port (last set of fields cannot be removed)
* **Test button**: validates the Manager Host Name or IP Address connection only (not port field)
    * Field validation error if the field is left empty
    * Field validation error if the format is incorrect
* **Cancel button**: causes changes to not be saved
* **Save Settings button**: causes fields to be validated and changes to be saved regardless of validation status 
    * Manager server field validation error if there's a connection problem or invalid format
    * Port field validation error if the port's value isn't between 0 to 65,535.
    * Field validation error if either field is left empty while the other is filled in
    * If both fields are left empty and user saves settings, fields will not persist on the page.
    * Attempts to leave page without saving edits will cause a confirmation message to appear stating changes will not be saved if the action continues
    * Toast notification appears when save is completed / successful

Contributors: Alissa Lee (IBM UX Design) Gunnar Mills (IBM Front-End Dev), Ratan Gupta (IBM Engineering)


## LDAP - server management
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
    * Toast notification appears when save is completed / successful


System Admins need to understand which certificates are being used for authentication, and should be able to quickly go to the appropriate panel to change them.
* **3 file upload options**: CA certificate file, client certificate file, SSL certificate file
* **Manage Certificates button**: causes the **SSL Certification** panel to display

Contributors: Alissa Lee (IBM UX Design) Becca Shaw (IBM Front-End Dev), Tom Joseph (IBM Engineering)


## LDAP - SSL certificate uploads
[SSL Certificate -- InVision Mockups](https://ibm.invisionapp.com/share/7FNYCEZHU6B#/318878222_LDAP_Manage_Groups)

Contributors: Alissa Lee (IBM UX Design) Becca Shaw (IBM Front-End Dev), Jayanth Othayoth (IBM Engineering)

System Admins need to be able to manage the connection to the LDPA server/s -- add, edit, remove
* In AMI, it looks like they show the valid dates for SSL certificate file "valid from A, valid until Z". I’m assuming this data would be valuable to show to the user as they upload their file. Would this information also be available for the CA and client certificate files (since the CA, client and SSL are the files we are giving our users the ability to upload in the LDAP settings page?)


## LDAP - Generate Certificates

System Admins need to be able to manage the connection to the LDPA server/s -- add, edit, remove

Contributors: Alissa Lee (IBM UX Design) Becca Shaw (IBM Front-End Dev), Jayanth Othayoth (IBM Engineering)



## LDAP: Local Account User Management
(Intel team here)

## Virtual Media and Firmware

## IP KVM

## Remote Logging: Manage Server