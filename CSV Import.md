DOC ﻿STATUS: Final Draft 

TODO: Proofread for accuracy.  
TODO: Confirm the 'How to download' is the actual way to download Excavator.CSV.

![](https://raw.githubusercontent.com/wiki/NewSpring/excavator/images/ImportIcon.jpg)

## Intro  
This documentation applies to the import of data into Rock using comma separated value (CSV) files.  These are text files where columns of data are separated by commas.  These files can be prepared in any text editor, or in any spreadsheet application that can write to the CSV format (including Excel, Open Office, Libre Office, Google Sheets). 

## Links
[**What's Currently Supported?**](#WhatIsSupported)  
[**What's In Development?**](#WhatIsInDevelopment)  
[**What Won't Be Covered?**](#WhatWontBeCovered)  
[**General Import Rules**](#GeneralImportRules)  
[**How to Prepare Individual Information**](#IndividualInformation)  
[**How to Prepare Family Information**](#FamilyInformation)  
[**How To Import Your Files**](#HowTo)  
[**FAQ and Hints**](#Notes)  
[**How to Report Bugs or Request Enhancements**](#Bugs)  
[**Known Issues**](#Issues)  

- [Sample Individual.csv](https://github.com/NewSpring/Excavator/blob/master/Excavator.CSV/Individual.csv)
- [Sample Family.csv](https://github.com/NewSpring/Excavator/blob/master/Excavator.CSV/Family.csv)

## <a name="WhatIsSupported"></a>What's Currently Supported?
Excavator.CSV currently supports the following:  
- Individual data  
- Custom attributes for individuals  
- Family relationships  
- Visitor relationships  
- Household locations  

## <a name="WhatIsInDevelopment"></a>What's In Development?

Transactions (maybe).  
Bulk loading of Person Attributes post import (maybe).  

## <a name="WhatWontBeCovered"></a>What Won't Be Covered?

Everything else.

## <a name="GeneralImportRules"></a>General Import Rules
The following general import rules apply:  

* Your CSV file must have a column header line.  
* Columns must be in the exact order shown.  
* The CSV file must use "," as the separator.  If you have fields that contain a ",", then the field content must be enclosed in quotes, e.g. "Flat 1, This Street".  
* FamilyId must be unique for each family.  
* PersonId must be unique for each individual.
* The FamilyName from the Individual.csv file will be used when setting up the family, unless you are just importing the Family.csv file.
* Dates can be formatted as MM/DD/YYYY or MM/DD/YY, but we recommend using the standard [ISO 8601](http://en.wikipedia.org/wiki/ISO_8601) format: YYYY-MM-DD.  Including leading zeros: 08/05/2010, not 8/05/2010. (**Warning!** See the section **WARNING! Excel, CSV Files and Date Formats** below.)
* Defined Types should be set-up prior to import. (See **How to set up Defined Types** below.)
* Custom attributes will be added to the appropriate person.  If the person attribute does not exist, it will be created with the column header name (e.g. 'MyNewAttribute', or 'My New Attribute').

####How to set up Defined Types

Defined Types are pre-defined attributes that have a limited set of options in Rock. For example - Marital Status can be 'Single', 'Married' etc.  Here are some guidelines for setting up defined types.  
  
* If you have additional values in your data for defined types, you should add them to the default list **before** starting the import.  
* Excavator will add any values that do not already exist in any of the lists - but it is good practice for you to know that you have all the values you want.  
* The list of Defined Types used in Excavator.CSV is: Prefix (Title), Suffix, Marital Status, Connection Status, Record Status, School, State, Country and Campuses.

>**Hint:** 
>
>You can use Rock to view and maintain Defined Types.  Navigate to Admin Tools, General Settings, **Campuses** or **Defined Types**.
>
>You can also go straight to the following URL:
>
>>http://rock.rocksolidchurchdemo.com/page/119?definedTypeId=3
>
>Change 'http://rock.rocksolidchurchdemo.com' to the address for your database.  Change '3' to the ID number from the defined type you want to view or maintain.  See the table below.
>
>Or you can run the following SQL commands to confirm that Rock is loaded with all the defined values you need:  
>
>For Campus:
>>select * from campus;
>
>For all the others:
>>select * from definedvalue where definedtypeid = {ID} order by [order];
>
>Replace {ID} with one of these IDs:
>
>| Use this ID | to get a list of 
>|:------:|-------------------------------------|
>| 2 | Record Status  
>| 3 | Inactive Record Reason
>| 4 | Connection Status
>| 5 | Title (Prefix)
>| 6 | Suffix  
>| 7 | Marital Status  
>| 28 | Address State 
>| 34 | School
>| 45 | Countries  

####**WARNING! Excel, CSV files and Date Formats**  

When Excel opens a CSV file it parses anything that looks like as a date.  So if you open a CSV file that has a date that looks like this: "08/05/2010" or "2010-05-08" it will turn it into this: "8/5/2010".  So don't open your prepared CSV files in Excel and then save them again: this will screw up your date formatting.

Instead - **use Excel to prepare your files and save them as Excel files (XLS or XLSX) until you are ready to import**.  This retains the date formatting.  When you are ready to import, save the files as CSV files.  The dates will be saved in the format you see on your screen - "08/05/2010" will be saved as "08/05/2010".  Then import the CSV file.  

If you need to make changes - edit the XLS file and follow the same process - don't edit the CSV file.

If you do need to edit a CSV file with dates in it then rename it to a .TXT file, open the file with Excel and, as a part of the file import steps, specify that all the date columns are Text, not Date and not General.  (Or use a different tool that doesn't reformat the dates.)

## <a name="IndividualInformation"></a>How to Prepare Individual Information

- [**Sample Individual.csv**](https://github.com/NewSpring/Excavator/blob/master/Excavator.CSV/Individual.csv)

Each person listed on a separate row in the **Individual.csv** file will be added to the Person table in the Rock database as individuals.  They will be linked to their corresponding Family based on the FamilyId that you specify. 

The **Individual.csv** file should have the following columns:  

|Column  | Type  | Comment |
|---------------|--------|-----------------------------------------------------------------------------|
|**FamilyId** | string |**Mandatory.**  Must be unique for each family.  |
|**FamilyName** | string |Used to set the Family Group name.  |
|**PersonId** | string |**Mandatory.**  Must be unique.  |
|**Prefix** | string  |Rock Defined Type: Title (Mr., Mrs. etc). Punctuation will be ignored: Mr and Mr. are treated the same.  |
|**FirstName** | string | |
|**NickName** | string |The Rock Nickname.  Will default to FirstName if no NickName is given.  |
|**MiddleName** | string |
|**LastName** | string | |
|**Suffix** | string |Rock Defined Type: Suffix (Sr., Jr., etc.).  |
|**FormerName** | string |Person Attribute: FormerName.  |
|**FamilyRole** | string |Either 'Adult' or 'Child'. |
|**MaritalStatus** | string |Rock Defined Type: Marital Status (Married, Single, etc.)  |
|**ConnectionStatus** | string |Rock Defined Type - Connection Status. (Visitor, Member, Attendee, etc.)  |
|**RecordStatus** | string |Rock Defined Type: Record Status (Active, Inactive).   |
|**IsDeceased** | string |(Yes/No/blank).  If Yes then RecordStatus will be set to Inactive.  |
|**CreatedDate** | string |Parses to date. If not set then the date of import will be used.  |
|**HomePhone** | string ||
|**MobilePhone** | string ||  
|**WorkPhone** | string || 
|**SMS Allowed?** | string |(Yes, No, blank).  Set's the SMS Allowed flag for the MobilePhone number only.  Defaults to 'No' if not specified.  |
|**Email** |string || 
|**SecondaryEmail** | string |Person Attribute.  |
|**IsEmailActive** | string |(Yes, No, blank).  Set's the Email Active flag for Email.   Defaults to 'Yes' (Email Active) if not set.  |
|**Allow Bulk Email?** | string |(Yes, No, blank). Set's the Person's Email Preference setting to Email Allowed (Yes), or No Mass Emails (No).  |
|**Gender** | string |m/male f/female - not case sensitive.  |
|**Age** | string |Not used.  |
|**DateOfBirth** | string |Parses to date.|
|**MembershipDate** | string |Parses to date.|  
|**SalvationDate** | string |Parses to date.|
|**BaptismDate** | string |Parses to date.|  
|**AnniversaryDate** | string |Parses to date.|  
|**FirstVisit** | string |Parses to date.  **Note:** This date is used by the 'Attendance Duration' badge. |  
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

The only **mandatory** fields are FamilyId and PersonId.  You could leave all the other columns blank (but that wouldn't make a lot of sense).  

You may add up another 89 columns of your own Person Attributes after the Twitter column.  These attributes will be added if they are not already set up.  

Excavator will not set up any new Person Attributes if there are no values in any of the rows for that column.

The maximum number of columns in the Individual.csv file is 131.  

>**Hint:** If you would prefer to save the notes fields (GeneralNote, MedicalNote, SecurityNote) as Person Attributes, not as Timeline notes, then use Person Attribute columns with different names.  For example, to add a medical note field that you can view in Extended Attributes and display in the Childhood Information group, than add a column named something different, like 'Note-Medical.'  This will then be saved as a Person Attribute which you can allocate to the Childhood Information group.  

**What if I don't use one of the Person Attributes that are included in the Individual.csv file, like 'FormerName' or 'SalvationDate'?**  
That's fine: just leave that column empty and the attribute will not be created.

## <a name="FamilyInformation"></a>How to Prepare Family Information

- [**Sample Family.csv**](https://github.com/NewSpring/Excavator/blob/master/Excavator.CSV/Family.csv)

Each family listed in the **Family.csv** file will be added to the Group table in the Rock database as family groups.  

The **Family.csv** file should have these columns:   

|Column  | Type  | Comment |
|---------------|--------|-----------------------------------------------------------------------------|
|**FamilyId** | string |**Mandatory.**  Must be unique.   |
|**FamilyName** | string | |  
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

The only **mandatory** field is FamilyId.  You could leave all the other columns blank (but that wouldn't make a lot of sense).  

The primary address will be loaded with an address type of 'Home.'  The secondary address will be loaded with an address type of 'Work.'  The 'Mailing' and 'Location' flags will be turned on for both addresses.  

## <a name="HowTo"></a>How To Import Your Files

Follow these steps to download and install the Excavator:

1. Go to the [Download Excavator](https://github.com/NewSpring/Excavator/blob/master/Excavator.zip) page.  Right click the 'View the full file' link, and select 'Save link as'.  Specify where, on your PC, you want to save the Excavator.zip file.

2. Unzip the downloaded Excavator file.  You will have these four files:  

* Excavator.exe  
* Excavator.CSV.dll  
* Excavator.F1.dll  
* Excavator.exe.config  

You are now ready to Excavate!

>**Warning!**
>Remember to take a backup of your database before you run Excavator.  Then you'll be able to recover if anything goes wrong during your import.

Follow these steps to import your files:

1. Prepare your **Family.csv** and **Individual.csv** files ready for import.

2. Run **Excavator.exe**.  
![](https://raw.githubusercontent.com/wiki/NewSpring/excavator/images/FrontPage.jpg)  
> **Hint:** Make sure you don't have the import files open when you try to run Excavator - you will get an error message if you do.

3. Make sure 'CSV' download is selected.

4. Click **Upload**.  Select your files for import and click Open.  You should get a green message, "Successfully read import file."

5. Click **Connect**.  This will open a dialog box where you specify the connection details for your database.  Enter the address of your database (e.g. http://rock.rocksolidchurchdemo.com or localhost), the name of your database, and a user name and password to access the database. Click OK.  (Give the connection a couple of seconds before you click OK to allow the database connection to be established.)  If a connection can be established you will be given a green message saying 'Successfully connected to the Rock database.'  
![](https://raw.githubusercontent.com/wiki/NewSpring/excavator/images/SQLConnection.jpg)
  
5. Click Ok.

6. You can preview the structure of your data by viewing the first row of the import tables you have selected.  Click Next.  
![](https://raw.githubusercontent.com/wiki/NewSpring/excavator/images/Preview.jpg)

7. Enter the Rock User who will be running the import. The default user is Admin but if you want a specific import user to be tied to the imported records (for later reporting purposes) you should create this user in Rock beforehand. 

8. Copy the PasswordKey and PasswordEncryption values from your web.config file in the root of your web site.  Do not include quotes.   
![](https://raw.githubusercontent.com/wiki/NewSpring/excavator/images/ImportConfig.jpg)

9. Click Next.  This will start the import.

10. If something goes wrong an error message will be displayed.  The error message will be copied to a log file in the Log subdirectory where you installed Excavator.exe.  Click the 'OK' at the bottom of the error message to close the error screen.  If an error occurs like this then NO changes will be made to your database: the source or the cause of the error will need to be fixed in order to proceed.  

11. If all goes well, you will see a screen like this:  
![](https://raw.githubusercontent.com/wiki/NewSpring/excavator/images/Success.jpg)

12. Click Close.

## <a name="Notes"></a>FAQ and Hints

**Should I cull my data before I bring it across, or just bring over everybody?**  

This is a matter of personal choice.  Here are some things to consider:  
* You could just bring over everybody if you're in a hurry to get going, then either make unwanted people inactive, or merge them to a 'TO DELETE' person to get rid of them.  
* It is much quicker to purge your data in a spreadsheet.  
* If you track visit dates, you could use Excel to set an inactive status on anyone who hasn't attended in the last 3 years.  
* The downside of not bringing it over is feeling like a big church whenever someone makes a return visit.  They think, "I already did this" when we want them to feel welcomed and remembered.  
* Here is someone else's experience: *"We went through the process of culling our data and ultimately we decided to bring it all over.  We have about 10 years worth of person data and Rock enables us to easily deactivate people or assign an inactive status.  Plus there's no extra cost per person like there is with other systems."*

**How can I create unique FamilyIds and IndividualIds?**  

Here are some hints on generating unique FamilyIds and PersonIds, if you don't have unique values in your data already.  Copy these formulas all the way down the Id columns.

* FamilyId generation: =IF(B4<>B3,A3+1,A3) 
* PersonId generation: =ROW()-1 

>**Hint**: In Excel you can use VLOOKUP to check for matching FamilIds and FamilyNames between the Family and Individual worksheets.

**Do my files need to be sorted in any particular order?**  

No, but they will process faster if they are sorted by FamilyId. 

**How long does the import take?**  

To import 100 families and 100 individuals takes around 12 minutes.  

**The import program doesn't look like it's doing anything.  Is it still working?**  

Yes - just be patient.  The import process takes a little time.  You will get a message every 500 Individual's processed.  And you will get a process completed message at the end.

**How can I abort the import?**  

Close the Import windows by clicking the close window [X] button.     

**Can I run multiple imports?**  

Yes - as long as each import batch has unique FamilyIds and PersonIds.

* The import should not fail if it doesn't have anything to import. It will just report back to the main UI and display complete.
* Imports won't fail when you have a duplicate FamilyID or PersonID. Instead the duplicate ID will be skipped.

**Can I run another import at a later date?**  

Yes.  Just make sure you are using unique FamilyIds and PersonIds.

>**WARNING!**: This currently fails and will be fixed soon.

**How can I check if I have already added this family or this person?**

Follow these steps to check if you have already added a family or a person in a previous import.  Note this checking is only based on FamilyId and PersonId.

To check if any of your PersonId's already exist in your db run the SQL:  

 >   select foreignid,nickname,surname from person where foreignid is not null order by foreignid

Export the output to a new worksheet in Excel.  Use VLOOKUP to look for matches between PersonId and foreignid.  If you find a match - this PersonID already exsts in your database.  

To check if any of your FamilyId's already exist in your db run the SQL:

 >   select foreignid,name from [group] where grouptypeid=10 and foreignid is not null order by foreignid

Export the output to a new worksheet in Excel.  Use VLOOKUP to look for matches between FamilyId and foreignid.  If you find a match - this FamilyId already exists in your database.  

**Can I import only the Family.csv file, or only the Individual.csv file?**  

You can import the Family.csv by itself, as long as you match the FamilyID's to the FamilyIDs you use in the Individual.csv you are going to import. The Individual import looks for a pre-existing FamilyID to add people to before creating a new one.

You can import the Individual.csv file by itself.  This will look for a pre-existing Family group with a matching FamilyID.  If it finds one, it will add individuals to this family.  If it doesn't find an existing family it create a new family group with the family name in the Individual.csv file.  If you import Individual.csv *first* or *only* then Family groups will be created, but the family will have no campus links and no addresses.

>**Note:** Import uses the FamilyName from the Individual.csv file if you are importing both Family.csv and Individual.csv at the same time.

**How can I flag a person that I need to follow up after the import?**  

If you want to flag a person or family for follow up action after the import you could do this:

1. Add these columns to your Individual.csv file: ActionRequired, ActionRequiredComment.  
2. Set ActionRequired to Yes and add an appropriate comment to those individuals that you need to follow up.  
3. Optional: After import allocate the ActionRequired and ActionRequiredComment Person Attributes to an appropriate Attribute Category (e.g. Data Integrity).  
4. Set up a data view to select Individuals where ActionRequired is equal to Yes.  
5. Create a report based on this data view listing the ActionRequiredComment.  

**How can I import dates to Person Attributes?**  

Dates are imported, parsed to the YYYY-MM-DD format, then stored as text fields.  You can change the format and behavior of a date Person Attribute by changing it's type from 'Text' to 'Date' after the import.

**How can I import lists?**  

Follow these steps if you want to import lists of values.  For example:  
T-shirt size: Small,Medium,Large,XLarge  
Favorite t-shirt color: Red,Blue,Green,White,Black  

1. Add the columns to your Individual.csv file: T-shirt Size, T-shirt Color.  
2. Set each individual's values from your data.  
3. You can allow the import to create the Person Attributes, or you can set them up prior to the import.  
4. The import will give the attribute a Type of 'Text.'  After the import (or before if you set up the attribute prior to import), modify the Person Attribute, change the type from Text to 'Single-Select' or 'Multi-Select', and add the list of possible values - e.g. 'Red,Blue,Green,White,Black' for 'Favorite T-shirt Color'.

Now, whenever you edit this person's extended attributes you will have a drop down showing the possible values for these attributes.

>**Important!**   
>
>* If you do not add all the list possibilities to the Person Attribute Values (e.g. you only add 'Red,Blue,Green,White', and someone has a value of 'Black', their attribute will not be displayed when you view their Extended Attributes, and they will lose this value when this Extended Attribute is next saved.
>
>* If you are importing lists of multi-select values, e.g. "Red,Blue" (this person's favorite T-shirt colors are red AND blue), or "Has done course 1,Has done course 2", then make sure there is no space after the comma.  I.e. don't do this: "Red, Blue" (note the space after the comma).  

**Why can't I see the Person Attributes values I've imported?**  

After Import you will need to allocate added Person Attributes to Attribute Categories in order to display them.  All new Person Attributes added by Excavator as a part of the import process are added with no allocated Attribute Category.

>**Hint:** 
>Follow these steps to set up Rock to show Extended Attributes at the bottom of the Person Edit Page (Edit Individual):  
>
>1. Open an Edit Person page.  
>2. Open Page Zones.  
>3. Expand the Page Blocks for the Main page zone.  
>4. Add a Page Zone.  Give it the name of your Attribute Category, and select 'Attribute Values' (from under CRM > Person Details group.)  
>5. Click Save and Done.  
>6. Refresh the screen.  
>7. Open the page's Block Configuration.  
>8. Open the Block Properties for the newly added block.  
>9. Select the Category of attribute values you want to display.  
>10. Click Save and refresh the page.  
>11. Repeat this process for as many of the Attribute Categories you want to display on the Edit Person page.  

## <a name="Bugs"></a>How to Report Bugs or Request Enhancements

If something goes wrong you can log an issue [here](https://github.com/NewSpring/Excavator/issues).

You can log an enhancement request [here](https://github.com/NewSpring/Excavator/issues).

## <a name="Issues"></a>Known Issues

Watch [https://github.com/NewSpring/Excavator/issues](https://github.com/NewSpring/Excavator/issues) for a list of current issues.  Set the filter to "is:issue is:open csv is:title" to see only Excavator.CSV issues.


