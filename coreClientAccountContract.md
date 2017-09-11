Account Holder Information Fields
* accountholderFirstName
* accountholderLastName
* accountholderFullLegalName
* accountholderExternalAccountNumber
* accountholderAccountDocuments

Account Holder Personal Information Fields
* accountholderCountryOfCitizenship
* accountholderUniqueIdentifierType
* accountholderUniqueIdentifierData
* accountholderVerificationDocuments

Account Information Fields
* accountDateCreated
* accountStatus - active, suspended, closed

Account Authentication Fields
* accountAuthOwnerPassword - An SEString containing a hash of the account holders password. Used to validate that requests are being made by the account holder themselves. 
* accountAuthAutoPassword - An SEString containing a hash of the platform generated account password to be used in performing automated transactions by the platform
* accountAuthAdminPassword - An SESting containing a hash of the platform generated account password to be used in performing administrative account changes 
* accountAuthRootPassword - An SEString containing a hash of the developer specified account password to be used in performing low level debug changes. Intended for use during development and not recommended for use in production. 

