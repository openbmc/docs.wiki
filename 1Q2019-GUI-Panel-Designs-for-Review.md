## SNMP Settings
https://ibm.invisionapp.com/share/7FNYCEZHU6B#/318873185_SNMP_Default

System Admins need to manage the connection to the SNMP server/s -- add, edit, remove, test connection
* **Add manager button**: adds another set of fields for SNMP server (both manager server and port)
* **Remove button**: removes the set of fields both manager server and port (last set of fields cannot be removed)
* **Test button**: validates the Manager Host Name or IP Address connection only (not port field)
    * Field validation error if the field is left empty
    * Field validation error if the format is incorrect
* **Cancel button**: causes changes to not be saved
* **Save Settings button**: causes fields to be validated and changes are saved regardless of validation status 
    * Manager server field validation error if there's a connection problem or invalid format
    * Port field validation error if the port's value isn't between 0 to 65,535.
    * Field validation error if either field is left empty while the other is filled in
    * If both fields are left empty and user saves settings, fields will not persist on the page.
    * Attempts to leave page without saving edits will cause a confirmation message to appear stating changes will not be saved if the action continues
    * Toast notification appears when save is completed / successful

Contributors: Alissa Lee (IBM UX Design) Gunnar Mills (IBM Front-End Dev), Ratan Gupta (IBM Engineering)


## LDAP - server management
[https://ibm.invisionapp.com/share/7FNYCEZHU6B#/318878222_LDAP_Manage_Groups](https://ibm.invisionapp.com/share/7FNYCEZHU6B#/318878222_LDAP_Manage_Groups)
[https://ibm.invisionapp.com/share/7FNYCEZHU6B#/318878221_LDAP_FTU](https://ibm.invisionapp.com/share/7FNYCEZHU6B#/318878221_LDAP_FTU)

System Admins need to manage the connection to the SNMP server/s -- add, edit, remove, test connection


Fields to enter by user: #177 (comment)
File upload (3 options): CA certificate file, client certificate file, SSL certificate file
Outstanding Questions:
1- Is SSL certificate file only relevant to the LDAP setting configuration or is that a requirement somewhere else in the GUI?
2- In AMI, it looks like they show the valid dates for SSL certificate file "valid from A, valid until Z". I’m assuming this data would be valuable to show to the user as they upload their file. Would this information also be available for the CA and client certificate files (since the CA, client and SSL are the files we are giving our users the ability to upload in the LDAP settings page?)

Contributors: Alissa Lee (IBM UX Design) Becca Shaw (IBM Front-End Dev), Tom Joseph (IBM Engineering)

System Admins need to be able to manage the connection to the LDPA server/s -- add, edit, remove


## LDAP - SSL certificate uploads
Contributors: Alissa Lee (IBM UX Design) Becca Shaw (IBM Front-End Dev), Jayanth Othayoth (IBM Engineering)

System Admins need to be able to manage the connection to the LDPA server/s -- add, edit, remove


## LDAP - Generate Certificates
Contributors: Alissa Lee (IBM UX Design) Becca Shaw (IBM Front-End Dev), Jayanth Othayoth (IBM Engineering)

System Admins need to be able to manage the connection to the LDPA server/s -- add, edit, remove



## LDAP: Local Account User Management
(Intel team here)

## Virtual Media and Firmware

## IP KVM

## Remote Logging: Manage Server