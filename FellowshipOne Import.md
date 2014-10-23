STATUS: Draft  

This documentation applies to the import of data into Rock using FellowshipOne's database. You will need a copy of your database in an MDF format (you will need to specifically request this from them, otherwise they will give you an Access .mdb).

## Links
- Section headers


## What's Currently Supported?
We currently support the following:
- Accounts
- Addresses
- Batches
- Communication
- Companies
- Contributions
- Families (excluding visitors)
- Individuals
- Pledges
- Notes
- Users

## What's In Development?
- TODO: document what we plan to support

## What Won't Be Covered?
- TODO: document what won't be covered

## Individual Information
- TODO: document all fields for Individuals

## Family Information
- TODO: document all fields for Family

## Contribution Information
- TODO: document

## Account Information
- TODO: document

## Address Information
- TODO: document

## Communication Information
- TODO: document

## Pledge Information
- TODO: document

## User Information
- TODO: document

## Import Notes & Tips



=========
<b>Fellowship One Conversion Notes:</b>

Completed:
* Accounts
* Addresses
* Batches
* Communication
* Companies
* Contributions
* Families (excluding visitors)
* Individuals 
* Pledges
* Notes
* Users

Coming Soon:
* Requirements

Inconsistent/Not Supported**:
* Assignments
* Attendance
* Attributes
* Campuses***
* Groups
* Ministries
* RLC (Room, Location, Class)

** These tables depend on the specific structure of your church's ministries and groups.  Given enough sample data, it's possible generic import maps could be added.  Otherwise these import maps are custom to each church.

*** If you are a multi-site church and have contributions tied to campuses, enter each campus in Rock before starting the import.  The Pledge & Contribution maps look for an exact match on the name or shortcode to assign campuses.

