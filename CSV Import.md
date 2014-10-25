STATUS: Draft -     **Signed out to ElimAdmin**

## Intro  
This documentation applies to the import of data into Rock using CSV (comma separated value) files.  These are text files where columns of data are separated by commas.  These files can be prepared in Excel, and saved in CSV format, or they can be prepared in any text editor.

## Links
[What's Currently Supported?](#WhatIsSupported)  
[What's In Development?](#WhatIsInDevelopment)
[What Won't Be Covered?](#WhatWontBeCovered)  
[General Import Rules](#GeneralImportRules)  
[Individual Information](#IndividualInformation)  
[Family Information](#FamilyInformation)  
[Import Notes & Tips](#Notes)  

- [Sample Individual.csv](https://github.com/NewSpring/Excavator/blob/master/Excavator.CSV/Individual.csv)
- [Sample Family.csv](https://github.com/NewSpring/Excavator/blob/master/Excavator.CSV/Family.csv)

## <a name="WhatIsSupported"></a>What's Currently Supported?
We currently support the following:  
- Individual data  
- Custom attributes for individuals  
- Family relationships  
- Visitor relationships  
- Household locations  

## <a name="WhatIsInDevelopment"></a>What's In Development?
- TODO: document what we plan to support

## <a name="WhatWontBeCovered"></a>What Won't Be Covered?
- TODO: document what won't be covered

## <a name="GeneralImportRules"></a>General Import Rules
The following general import rules apply:
* Your CSV file must have a column header line.
* Columns must be in the exact order shown below.
* Pre-defined attributes have a set of values in Rock; for example, Prefix, Marital Status, State, Country.  If you have additional values in your data, you should add them to the default list before starting the import.
* Custom attributes will be added to the appropriate person.  If the person attribute does not exist, it will be created with the header name.
* FamilyId must be a unique identifier.
* PersonId must be a unique identifier.
* Dates can be formatted as MM/DD/YYYY or MM/DD/YY, but we recommend using the standard [ISO 8601](http://en.wikipedia.org/wiki/ISO_8601) format: YYYY-MM-DD.
* The CSV file must use "," as the separator.  If you have fields that contain a ",", then the field content must be enclosed in quotes, e.g. "Flat 1, This Street".

## <a name="IndividualInformation"></a>Individual Information
- TODO: document all fields from Individual.csv, including possible values

The INDIVIDUAL.CSV file should have the following columns:

**FamilyId** - string - Must be unique for each family.  
**FamilyName** - string  - For when there is no separate family, this will be used as the Family name.  
**PersonId** - string - Must be unique.  
Prefix - string  - Rock Defined Type: Title (Mr., Mrs. etc). Punctuation will be ignored: Mr and Mr. are treated the same.  
FirstName - string  
NickName - string - The Rock Nickname will default to FirstName if no NickName is given.  
MiddleName - string  
LastName - string  
Suffix - string - Rock Defined Type: Suffix (Sr., Jr., etc.) 
FormerName - string - Person Attribute: FormerName. 
FamilyRole - string - Either 'Adult' or 'Child'.     ?? Visitor?
MaritalStatus - string - Rock Defined Type: Marital Status (Married, Single, etc.)
ConnectionStatus - string - Rock Defined Type - Connection Status. (Visitor, Member, Attendee, etc.)
RecordStatus - string - Rock Defined Type: Record Status (Active, Inactive).
IsDeceased - string - Yes/No/blank.  If Yes then RecordStatus will be set to Inactive.
CreatedDate - date - Rock Person core attribute.
HomePhone - string
MobilePhone - string
WorkPhone - string
SMS Allowed? - string - (Yes, No, blank).  Set's the SMS Allowed flag for the MobilePhone number only.
Email - string
SecondaryEmail - string - Person Attribute.
IsEmailActive - string - (Yes, No, blank).  Set's the Email Active flag for Email.
Allow Bulk Email? - string - (Yes, No, blank). Set's the 

TODO: continue from here.

DateOfBirth - date 
Gender - string - (m/male f/female)
Prefix string See Note *  
Suffix string See Note *  

FamilyRole string See Note *  
ConnectionStatus string See Note *  
RecordStatus string  
Campus string  
MembershipDate string (parses to date - use the following date format: MM/DD/YYYY)  
BaptismDate string (parses to date - use the following date format: MM/DD/YYYY)  
FirstVisit string (parses to date - use the following date format: MM/DD/YYYY)  
PreviousChurch string  
Employer string  
Position string  
School string  


?? Notes:
* The SMS flag for the Mobile number will be turned on by default.
* Email Allowed flag will be turned on by default.

## <a name="FamilyInformation"></a>Family Information
- TODO: document all fields from Family.csv, including possible values

Families listed in the family.csv file will be added to the Group table in the Rock database as family groups.  
The Family.csv file should have be in this format:  

### Family.csv
* FamilyId int           ?? int or string?
* FamilyName string  
* Campus string - Must be a valid Rock Campus, e.g. Main Campus
* Address string
* Address2 string
* City string
* State string - Must be a valid state for the country
* ZipCode string
* Country string - Must be a valid Rock country code, e.g. US
* SecondaryAddress string
* SecondaryAddress2 string
* SecondaryCity string
* SecondaryState string - Must be a valid state for the country
* SecondaryZipCode string
* SecondaryCountry string - Must be a valid Rock country code, e.g. US


## <a name="Notes"></a>Import Notes & Tips

------------------------------------------------------------------------------------------
Prepare the following files for import:
* Family.csv  
* Individual.csv  

Families listed in the family.csv file will be added to Group table in the Rock database as family groups.  

Individuals listed in the individual.csv file will be added to the Person table in the Rock database as individuals.

Make sure these files have the following structures:

### individual.csv

 /* This is the definition of the csv format for the individual.csv file:  
FamilyId,FamilyName,MemberId,Prefix,FirstName,NickName,MiddleName,LastName,Suffix,FormerName,FamilyRole,
MaritalStatus,ConnectionStatus,RecordStatus,HomePhone,MobilePhone,WorkPhone,Email,SecondaryEmail,
IsEmailActive,SMS Allowed?,Bulk Email Allowed?,Gender,Age,DateOfBirth,MembershipDate,
SalvationDate,BaptismDate,AnniversaryDate,FirstVisit,LastUpdated,PreviousChurch,Occupation,
Employer,School,General Note,MedicalNote,Security Note

?? Some minor changes compared with the following list.  
?? Is the order important?  
?? NOTE:



private const int FamilyId = 0;
private const int FamilyName = 1;
private const int PersonId = 2;
private const int Prefix = 3;
private const int FirstName = 4;
private const int NickName = 5;
private const int MiddleName = 6;
private const int LastName = 7;
private const int Suffix = 8;
private const int FormerName = 9;
private const int FamilyRole = 10;
private const int MaritalStatus = 11;
private const int ConnectionStatus = 12;
private const int RecordStatus = 13;
private const int HomePhone = 14;
private const int MobilePhone = 15;
private const int WorkPhone = 16;
private const int AllowSMS = 17;
private const int Email = 18;
private const int SecondaryEmail = 19;
private const int IsEmailActive = 20;
private const int AllowBulkEmail = 21;
private const int Gender = 22;
private const int Age = 23;
private const int DateOfBirth = 24;
private const int MembershipDate = 25;
private const int SalvationDate = 26;
private const int BaptismDate = 27;
private const int Anniversary = 28;
private const int FirstVisit = 29;
private const int LastUpdated = 30;
private const int PreviousChurch = 31;
private const int Occupation = 32;
private const int Employer = 33;
private const int School = 34;
private const int GeneralNote = 35;
private const int MedicalNote = 36;
private const int SecurityNote = 37;
private const int Facebook = 38;
private const int Instagram = 39;
private const int Twitter = 40;


?? Where is Title?  
?? Is the above list complete?  

* Note: before import, be sure to enter matching Prefix, Suffix, MaritalStatus, FamilyRole, ConnectionStatus Attribute values to your database so they match up on import.  If you don't do this, this will happen: ...

Follow these steps to check that Rock is loaded with all the values you need:  
?? -	Instructions on extracting values from the db, and how to transfer these to Excel, and how to use VLOOKUP to check each column and find any missing values…  
