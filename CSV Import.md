**Checked out to ElimAdmin**

EXCAVATOR.CSV STATUS: Beta. 
DOC ﻿STATUS: Draft 

TODO: Insert pic: ExcavatorCSV-Import.jpg  
TODO: Answer questions in *?? italics*.  
TODO: Consolidate FAQ page questions.

## Intro  
This documentation applies to the import of data into Rock using CSV (comma separated value) files.  These are text files where columns of data are separated by commas.  These files can be prepared in Excel, and saved in CSV format, or they can be prepared in any text editor.

## Links
[**What's Currently Supported?**](#WhatIsSupported)  
[**What's In Development?**](#WhatIsInDevelopment)
[**What Won't Be Covered?**](#WhatWontBeCovered)  
[**General Import Rules**](#GeneralImportRules)  
[**How to Prepare Individual Information**](#IndividualInformation)  
[**How to Prepare Family Information**](#FamilyInformation)  
[**How To Import Your Files**](#HowTo)  
[**Import Preparation Notes & Tips**](#Notes)  
[**How to Report Bugs or Make Enhancement Requests**](#Bugs)

- [Sample Individual.csv](https://github.com/NewSpring/Excavator/blob/master/Excavator.CSV/Individual.csv)
- [Sample Family.csv](https://github.com/NewSpring/Excavator/blob/master/Excavator.CSV/Family.csv)

## <a name="WhatIsSupported"></a>What's Currently Supported?
Excavator CSV currently supports the following:  
- Individual data  
- Custom attributes for individuals  
- Family relationships  
- Visitor relationships  
- Household locations  

## <a name="WhatIsInDevelopment"></a>What's In Development?
TODO: document what we plan to support

## <a name="WhatWontBeCovered"></a>What Won't Be Covered?
TODO: document what won't be covered

## <a name="GeneralImportRules"></a>General Import Rules
The following general import rules apply:  

TODO: Review this list of import rules for accuracy and completeness.  
TODO: Make sure the list of Defined Types is complete throughout.

* Your CSV file must have a column header line.  
* Columns must be in the exact order shown below.  
* Pre-defined attributes have a set of values in Rock; for example, Prefix, Marital Status, State, Country.  If you have additional values in your data, you should add them to the default list before starting the import.  
* Custom attributes will be added to the appropriate person.  If the person attribute does not exist, it will be created with the header name.  
* FamilyId must be a unique identifier.  
* PersonId must be a unique identifier.  
* Dates can be formatted as MM/DD/YYYY or MM/DD/YY, but we recommend using the standard [ISO 8601](http://en.wikipedia.org/wiki/ISO_8601) format: YYYY-MM-DD.  
* The CSV file must use "," as the separator.  If you have fields that contain a ",", then the field content must be enclosed in quotes, e.g. "Flat 1, This Street".  
* Excavator does not do any duplicate checking for individuals.  It is up to you to ensure that each Family and Individual in your files is unique.
* Excavator ignores any family groups (both the Family.csv line and any individuals in Individuals.csv that have that FamilyId) if the FamilyID is already found in the database.
* Excavator does, however, check that the FamilyId and the PersonId are unique.  *?? What does it do if it finds a duplicate or a record already existing in the db with one of these values?*
* Make sure you don't have the import files open when you try to run Excavator - Excavator wont run if you do.

***Reminder:*** before you import your files make sure you have entered corresponding values in the Rock Defined Type lists for all your matching values.  This includes Title, Suffix, MaritalStatus, FamilyRole, ConnectionStatus.   

*?? If you don't do this, this will happen: ...?*  

## <a name="IndividualInformation"></a>How to Prepare Individual Information

- [**Sample Individual.csv**](https://github.com/NewSpring/Excavator/blob/master/Excavator.CSV/Individual.csv)

Each person listed on a separate row in the **Individual.csv** file will be added to the Person table in the Rock database as individuals.  They will be linked to their corresponding Family based on the FamilyId that you specify. 

The **Individual.csv** file should have the following columns:  

|Column  | Type  | Comment |
|---------------|--------|-----------------------------------------------------------------------------|
|**FamilyId** | string | Mandatory.  Must be unique for each family.  |
|**FamilyName** | string |For when there is no separate family, this will be used as the Family name.  |
|**PersonId** | string |Mandatory.  Must be unique.  |
|**Prefix** | string  |Rock Defined Type: Title (Mr., Mrs. etc). Punctuation will be ignored: Mr and Mr. are treated the same.  |
|**FirstName** | string |Mandatory.  |
|**NickName** | string |The Rock Nickname will default to FirstName if no NickName is given.  |
|**MiddleName** | string |
|**LastName** | string |Mandatory.  |
|**Suffix** | string |Rock Defined Type: Suffix (Sr., Jr., etc.).  |
|**FormerName** | string |Person Attribute: FormerName.  |
|**FamilyRole** | string |Either 'Adult' or 'Child'.     *?? Visitor?  Defaults to what if not set?* |
|**MaritalStatus** | string |Rock Defined Type: Marital Status (Married, Single, etc.)  *?? Defaults to Single?*  |
|**ConnectionStatus** | string |Rock Defined Type - Connection Status. (Visitor, Member, Attendee, etc.)  *?? Defaults to Visitor.*  |
|**RecordStatus** | string |Rock Defined Type: Record Status (Active, Inactive).  *?? Defaults to Inactive.*  |
|**IsDeceased** | string |(Yes/No/blank).  If Yes then RecordStatus will be set to Inactive.  |
|**CreatedDate** | string |Parses to date. If not set then the date of import will be used.  *?? This will impact Rock's Length of Attendance badge values (how long someone has been at your church.*  |
|**HomePhone** | string |*?? Formatting examples?*  |
|**MobilePhone** | string ||  
|**WorkPhone** | string || 
|**SMS Allowed?** | string |(Yes, No, blank).  Set's the SMS Allowed flag for the MobilePhone number only.   *?? What does blank equate to? Yes or No?  Defaults to Yes if not specified.*  |
|**Email** |string || 
|**SecondaryEmail** | string |Person Attribute.  |
|**IsEmailActive** | string |(Yes, No, blank).  Set's the Email Active flag for Email.   *?? Defaults to Yes if not set.*  |
|**Allow Bulk Email?** | string |(Yes, No, blank). Set's the Person's Email Preference setting to Email Allowed (Yes), or No Mass Emails (No).  *?? Defaults to Yes if not specified.*  |
|**Gender** | string |(m/male f/female)  |
|**Age** | string |*?? What happens if no DateOfBirth is specified?*  |
|**DateOfBirth** | string |Parses to date.|
|**MembershipDate** | string |Parses to date.|  
|**SalvationDate** | string |Parses to date.|
|**BaptismDate** | string |Parses to date.|  
|**AnniversaryDate** | string |Parses to date.|  
|**FirstVisit** | string |Parses to date.|  
|**PreviousChurch** | string |Person Attribute.  |
|**Occupation** | string |Person Attribute: Position.  |
|**Employer** | string |Person Attribute.  |
|**School** | string |Rock Defined Type: School (Sr., Jr., etc.)   |
|**GeneralNote** | string |Rock Timeline general note.  |
|**MedicalNote** | string |Rock Timeline private note.  |
|**SecurityNote** | string |Rock Timeline private note.  |
|**Facebook** | string |Person Attribute.  |
|**Instagram** | string |Person Attribute.  |
|**Twitter** | string |Person Attribute.  |

You may add up another 89 columns of your own Person Attributes after the Twitter column.  These attributes will be added if they are not already set up.  

The maximum number of columns in the Individual.csv file is 131.  

If you would prefer to save the notes fields (GeneralNote, MedicalNote, SecurityNote) as Person Attributes, not as Timeline notes, then use Person Attribute columns with different names.  For example, to add a medical note field that you can view in Extended Attributes and display in the Childhood Information group, than add a column named something different, like 'Note-Medical.'  This will then be saved as a Person Attribute which you can allocate to the Childhood Information group.  

But what if you don't use one of the Person Attributes that are included in the Individual.csv file, like 'FormerName' or 'SalvationDate'?  That's fine: just leave that column empty and the attribute will not be created.

*?? Confirm that Excavator will not set up any Person Attributes if there are no values in any of the rows for that column.*

## <a name="FamilyInformation"></a>How to Prepare Family Information

- [**Sample Family.csv**](https://github.com/NewSpring/Excavator/blob/master/Excavator.CSV/Family.csv)

Each family listed in the **Family.csv** file will be added to the Group table in the Rock database as family groups.  

The **Family.csv** file should have these columns:   

|Column  | Type  | Comment |
|---------------|--------|-----------------------------------------------------------------------------|
|**FamilyId** | string |Mandatory.  Must be unique.   |
|**FamilyName** | string |Mandatory. |  
|**Campus** | string |Must be a valid Rock Campus, e.g. Main Campus. You can use the Campus name (Main Campus) or the Campus code (MAIN).  |
|**Address** | string || 
|**Address2** | string ||  
|**City** | string || 
|**State** | string |Rock Defined Type: Address State.  Must be a valid state for the country.  |
|**ZipCode** | string || 
|**Country** | string |Rock Defined Type: Countries.   Use the country code not the country name, e.g. US not United States. | 
|**SecondaryAddress** | string ||  
|**SecondaryAddress2** | string ||  
|**SecondaryCity** | string || 
|**SecondaryState** | string |Rock Defined Type: Address State.  Must be a valid state for the Secondary Country.  |
|**SecondaryZipCode** | string ||
|**SecondaryCountry** | string | Rock Define Type: Countries.   Use the country code not the country name, e.g. US not United States.  |

**Note:** The primary address will be loaded with an address type of 'Home.'  The secondary address will be loaded with an address type of 'Work.'  The 'Mailing' and 'Location' flags will be turned on for both addresses.  

## <a name="HowTo"></a>How To Import Your Files

Follow these steps to download and install the Excavator:

TODO: Confirm this is the actual way to download Excavator.CSV.

1. Go to the [Download Excavator](https://github.com/NewSpring/Excavator/blob/master/Excavator.zip) page.  Right click the 'View the full file' link, and select 'Save link as'.  Specify where, on your PC, you want to save the Excavator.zip file.

2. Unzip the downloaded Excavator file.  You will have these four files:  

* Excavator.exe  
* Excavator.CSV.dll  
* Excavator.F1.dll  
* Excavator.exe.config  

You are now ready to Excavate!

Follow these steps to import your files:

1. Prepare your **Family.csv** and **Individual.csv** files ready for import.

2. Run **Excavator.exe**.  
TODO: Insert pic: ExcavatorCSV-1.jpg

3. Make sure 'CSV' download is selected.

4. Click **Upload**.  Select your files for import and click Open.  You should get a green message, "Successfully read import file."

5. Click **Connect**.  This will open a dialog box where you specify the connection details for your database.  Enter the address of your database (e.g. rockrms.com, or localhost), the name of your database, and a user name and password to access the database. Click OK.  If a connect can be established you will be given a green message saying 'Successfully connected to the Rock database.'  
TODO: Insert pic: ExcavatorCSV-SQLConnection.jpg  
  
5. Click Next.

6. You can preview your data if you want to.  Click Next.  
TODO: Insert pic: ExcavatorCSV-2.jpg

7. Enter the User who will be running the import - e.g. Admin.

8. Copy the PasswordKey and PasswordEncryption values from your web.config file in the root of your web site.  Do not include quotes.  
TODO: Insert pic: ExcavatorCSV-3.jpg

9. Click Next.  This will start the import.

10. If something goes wrong an error message will be displayed.  The error message will be copied to a log file in the Log subdirectory where you installed Excavator.exe.  Click the 'OK' at the bottom of the error message to close the error screen.  If an error occurs like this then NO changes will be made to your database: the source or the cause of the error will need to be fixed in order to proceed.  

11. If all goes well, you will see a screen like this:  
TODO: Insert pic: ExcavatorCSV-4.jpg  - a pic of a successful import.

12. Click Close.

## <a name="Notes"></a>Import Notes & Tips

After Import you will need to allocate added Person Attributes to Attribute Categories in order to display them.  All new Person Attributes added by Excavator as a part of the import process are added with no allocated Attribute Category.

> **Hint:** 
> Follow these steps to set up Rock to show Extended Attributes at the bottom of the Person Edit Page (Edit Individual):  
>
> 1. Open an Edit Person page.  
> 2. Open Page Zones.  
> 3. Expand the Page Blocks for the Main page zone.  
> 4. Add a Page Zone.  Give it the name of your Attribute Category, and select 'Attribute Values' (from under CRM > Person Details group.)  
> 5. Click Save and Done.  
> 6. Refresh the screen.  
> 7. Open the page's Block Configuration.  
> 8. Open the Block Properties for the newly added block.  
> 9. Select the Category of attribute values you want to display.  
> 10. Click Save and refresh the page.  
> 11. Repeat this process for as many of the Attribute Categories you want to display on the Edit Person page.  

Follow these steps to check that Rock is loaded with all the defined values you need:  
TODO: add instructions

**How long does the import take?**  
To import 100 families and 100 individuals takes around 12 minutes.

**Can I run multiple imports?**  
Yes - as long as each import batch has unique FamilyIds and PersonIds.  Excavator will abort with an error if it encounters a FamilyId that has already been imported.

>**Hint:** If you do need to run imports at a later date...
>
>**How can I check if I have already added this family or this person?**  
>Follow these steps to check if you have already added a family or a person.  Note this checking is only based on FamilyId and PersonId.
>
>Check if any of your PersonId's already exist in your db.  
>Run the SQL:  
>
>    select foreignid,nickname,surname from person where foreignid is not null order by foreignid
>
>Export the output to a new worksheet in Excel.  Use VLOOKUP to look for matches between PersonId and foreignid.  If you find a match - this PersonID already exsts in your database.  
>
>Check if any of your FamilyId's already exist in your db.  
>Run the SQL:
>
>    select foreignid,name from [group] where grouptypeid=10 and foreignid is not null order by foreignid
>
>Export the output to a new worksheet in Excel.  Use VLOOKUP to look for matches between FamilyId and foreignid.  If you find a match - this FamilyId already exists in your database.  

**Can I import only the Family.csv file, or only the Individual.csv file?**  
Do not import only the Family.csv file by itself.  There is no way you can add people to the family groups later.  
You can import the Individual.csv file by itself.  This will add a family group with the family name in the Individual.csv file but the family will have no campus links and no addresses.

**How can a flag a person that I need to follow up after the import?**
If you want to flag a person or family for follow up action after the import you could do this:

1. Add these columns to your Individual.csv file: ActionRequired, ActionRequiredComment.  
2. Set ActionRequired to Yes and add an appropriate comment to those individuals that you need to follow up.  
3. Optional: After import allocate the ActionRequired and ActionRequiredComment Person Attributes to an appropriate Attribute Category (e.g. Data Integrity).  
4. Set up a data view to select Individuals where ActionRequired is equal to Yes.  
5. Create a report based on this data view listing the ActionRequiredComment.  

**How can I import lists?**
Follow these steps if you want to import lists of values.  For example:  
T-shirt size: Small,Medium,Large,XLarge  
Favorite t-shirt color: Red,Blue,Green,White,Black  

1. Add the columns to your Individual.csv file: T-shirt Size, T-shirt Color.  
2. Set each individual's values from your data.  
3. You can allow the import to create the Person Attributes, or you can set them up prior to the import.  
4. The import will give the attribute a Type of 'Text.'  After the import (or before if you set up the attribute prior to import), modify the Person Attribute, change the type from Text to 'Single Select' or 'Multi-Select', and add the list of possible values - e.g. 'Red,Blue,Green,White,Black' for 'Favorite T-shirt Color'.

Now, whenever you edit this person's extended attributes you will have a drop down showing the possible values for these attributes.

**Important!**   

* If you do not add all the list possibilities to the Person Attribute Values (e.g. you only add 'Red,Blue,Green,White', and someone has a value of 'Black', their attribute will not be displayed when you view their Extended Attributes, and they will lose this value when this Extended Attribute is next saved.

* If you are importing lists of multi-select values, e.g. "Red,Blue" (this person's favorite T-shirt colors are red AND blue), or "Has done course 1,Has done course 2", then make sure there is no space after the comma.  I.e. don't do this: "Red, Blue" (note the space after the comma).  


## <a name="Bugs"></a>How to Report Bugs or Make Enhancement Requests

If something goes wrong you can log an issue by following these steps:

TODO: add instructions.  

If you want to make a suggestion follow these steps:  

TODO: add instructions.  
