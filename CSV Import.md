STATUS: Draft -     **Signed out to ElimAdmin**

[Pic: CSVImport.jpg]

## Intro  
This documentation applies to the import of data into Rock using CSV (comma separated value) files.  These are text files where columns of data are separated by commas.  These files can be prepared in Excel, and saved in CSV format, or they can be prepared in any text editor.

## Links
[**What's Currently Supported?**](#WhatIsSupported)  
[What's In Development?](#WhatIsInDevelopment)
[What Won't Be Covered?](#WhatWontBeCovered)  
[General Import Rules](#GeneralImportRules)  
[Individual Information](#IndividualInformation)  
[Family Information](#FamilyInformation)  
[How To Import Your Files](#HowTo)  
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

* **Reminder**:* before you import your files make sure you have entered corresponding values in the Rock Defined Type lists for all your matching values.  This includes Title, Suffix, MaritalStatus, FamilyRole, ConnectionStatus.   

*?? If you don't do this, this will happen: ...?*  

## <a name="IndividualInformation"></a>Individual Information

Individuals listed in the individual.csv file will be added to the Person table in the Rock database as individuals.  They will be linked to the corresponding Family based on the FamilyId specified.

The INDIVIDUAL.CSV file should have the following columns:  

**FamilyId** - string - Must be unique for each family.  
**FamilyName** - string  - For when there is no separate family, this will be used as the Family name.  
**PersonId** - string - Must be unique.  
Prefix - string  - Rock Defined Type: Title (Mr., Mrs. etc). Punctuation will be ignored: Mr and Mr. are treated the same.  
**FirstName** - string  
**NickName** - string - The Rock Nickname will default to FirstName if no **NickName** is given.  
**MiddleName** - string  
**LastName** - string  
**Suffix** - string - Rock Defined Type: Suffix (Sr., Jr., etc.) 
**FormerName** - string - Person Attribute: FormerName.  
**FamilyRole** - string - Either 'Adult' or 'Child'.     ?? Visitor?  
**MaritalStatus** - string - Rock Defined Type: Marital Status (Married, Single, etc.)  
**ConnectionStatus** - string - Rock Defined Type - Connection Status. (Visitor, Member, Attendee, etc.)  
**RecordStatus** - string - Rock Defined Type: Record Status (Active, Inactive).  
**IsDeceased** - string - (Yes/No/blank).  If Yes then RecordStatus will be set to Inactive.  
**CreatedDate** - date - Rock Person core attribute.  
**HomePhone** - string  
**MobilePhone - string  
**WorkPhone*** - string  
**SMS Allowed?** - string - (Yes, No, blank).  Set's the SMS Allowed flag for the MobilePhone number only.   *?? What does blank equate to? Yes or No?*  
**Email** - string  
**SecondaryEmail** - string - Person Attribute.  
**IsEmailActive** - string - (Yes, No, blank).  Set's the Email Active flag for Email.  
**Allow Bulk Email?** - string - (Yes, No, blank). Set's the Person's Email Preference setting to Yes-Email Allowed, No-No Mass Emails.  
**Gender** - string - (m/male f/female)  
**Age** - int     ***?? What happens is no DateOfBirth is specified? ***  
**DateOfBirth** - date  
**MembershipDate** - string (parses to date)  
**SalvationDate** - string (parses to date)   
**BaptismDate** - string (parses to date)  
**AnniversaryDate** - string (parses to date)  
**FirstVisit** - string (parses to date)  
**PreviousChurch** - string - Person Attribute.  
**Occupation** - string - Person Attribute: Position.  
**Employer** - string - Person Attribute.  
**School** - string - Rock Defined Type: School (Sr., Jr., etc.)   
**GeneralNote** - string - Rock Timeline note.  
**MedicalNote** - string - Rock Timeline note.  
**SecurityNote** - string - Rock Timeline note.  
**Facebook** - string - Person Attribute.  
**Instagram** - string - Person Attribute.  
**Twitter** - string - Person Attribute.  

You may add up to 131 columns of your own Person Attributes after the Twitter column.  These attributes will be added if they are not already set up.

## <a name="FamilyInformation"></a>Family Information

Families listed in the family.csv file will be added to the Group table in the Rock database as family groups.  

The FAMILY.CSV file should have these columns:   

**FamilyId** - string - Must be unique.   
**FamilyName** - string  
**Campus** - string - Must be a valid Rock Campus, e.g. Main Campus. You can use the Campus name (Main Campus) or the Campus code (MAIN).  
**Address** - string  
**Address2** - string  
**City** - string  
**State** - string - Rock Defined Type: Address State.  Must be a valid state for the country.  
**ZipCode** - string  
**Country** - string - Rock Defined Type: Countries.   
**SecondaryAddress** - string  
**SecondaryAddress2** - string  
**SecondaryCity** - string  
**SecondaryState** - string - Rock Defined Type: Address State.  Must be a valid state for the Secondary Country.  
**SecondaryZipCode** - string  
**SecondaryCountry** - string - Rock Define Type: Countries.  

Note: Both the primary address and the secondary address will be linked to the Family as 'Home' address types.

## <a name="HowTo"></a>How To Import Your Files

Follow these steps to download the Excavator and import your files:

1. Download  
2. Unzip  
3. Run  

## <a name="Notes"></a>Import Notes & Tips

Follow these steps to check that Rock is loaded with all the values you need:  
?? -	Instructions on extracting values from the db, and how to transfer these to Excel, and how to use VLOOKUP to check each column and find any missing values…  
