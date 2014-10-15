# CSV import
This documentation applies to the import of data into Rock using CSV (comma separated value) files.  These are text files where columns of data are separated by commas.  These files can be prepared in Excel, and saved in CSV format, or they can be prepared in any text editor.

## What can be imported


## What CSV import does not cover (at this stage)

The following things are not catered for by the CSV import function:

## How to prepare your files for import

Prepare the following files for import:
* Family.csv  
* Individual.csv  

Families listed in the family.csv file will be added to Group table in the Rock database as family groups.  

Individuals listed in the individual.csv file will be added to the Person table in the Rock database as individuals.

Make sure these files have the following structures:

### family.csv   
* FamilyId int  
* FamilyName string  

### individual.csv
* PersonId int  
* FamilyId int  
* FamilyName string --for when there is no separate family  
* FirstName string  
* NickName string  
* LastName string  
* Email string  
* IsEmailActive string (true/false)  
* DateOfBirth string (parses to date - use the following date format: MM/DD/YYYY)  
* Gender string (m/male f/female)  
* Prefix string See Note *  
Suffix string See Note *  
MaritalStatus string See Note *   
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

?? Where is Title?  
?? Is the above list complete?  

* Note: before import, be sure to enter matching Prefix, Suffix, MaritalStatus, FamilyRole, ConnectionStatus Attribute values to your database so they match up on import.  If you don't do this, this will happen: ...

Follow these steps to check that Rock is loaded with all the values you need:  
?? -	Instructions on extracting values from the db, and how to transfer these to Excel, and how to use VLOOKUP to check each column and find any missing values…  

Put your files here, ready for upload:  (your upload directory)  

## How to Import your CSV files

Take a backup of your database so you can roll back if you need to.  
  
Download and install the Rock Excavator by following these steps:  
1.	Go to …  
2.	Download …  
3.	Unzip …  
  
Run the Rock Excavator by following these steps:  
4.	Run …  
5.	Point to the directory where you have your Family.csv and Individual.csv files saved.  
6.	Press ‘Import.’  
  
## What to do if something goes wrong

