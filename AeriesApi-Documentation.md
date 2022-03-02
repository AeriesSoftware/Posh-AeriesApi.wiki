# AeriesApi module 

## [Add-AeriesActivity]
## Synopsis
Add an Activity/Award to Aeries 

## Syntax
```PowerShell
Add-AeriesActivity [-SchoolCode] <Int16> [-StudentID] <Int32> [[-DateEntered] <DateTime>] [[-TypeCode] <String>] [[-ActivityOrAwardCode] <String>] [[-Name] <String>] 
[[-StartDate] <DateTime>] [[-EndDate] <DateTime>] [[-Hours] <Decimal>] [[-ReasonCode] <String>] [[-SeasonCode] <String>] [[-StatusCode] <String>] [[-TransportationDate] 
<DateTime>] [[-TransportationStatusCode] <String>] [[-CareerPathwayCode] <String>] [[-Comment] <String>] [<CommonParameters>]
```
## Description
The Add-AeriesActivity cmdlet is used to create an Activity/Award in Aeries for a given StudentID at the SchoolCode

## Parameters
### SchoolCode


- **Type**: Int16
- **DefaultValue**: 0
- **ParameterValue**: Int16
- **PipelineInput**: false
- **Position**: 1
- **Required**: true
### StudentID


- **Type**: Int32
- **DefaultValue**: 0
- **ParameterValue**: Int32
- **PipelineInput**: false
- **Position**: 2
- **Required**: true
### DateEntered


- **Type**: DateTime
- **ParameterValue**: DateTime
- **PipelineInput**: false
- **Position**: 3
- **Required**: false
### TypeCode


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 4
- **Required**: false
### ActivityOrAwardCode


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 5
- **Required**: false
### Name


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 6
- **Required**: false
### StartDate


- **Type**: DateTime
- **ParameterValue**: DateTime
- **PipelineInput**: false
- **Position**: 7
- **Required**: false
### EndDate


- **Type**: DateTime
- **ParameterValue**: DateTime
- **PipelineInput**: false
- **Position**: 8
- **Required**: false
### Hours


- **Type**: Decimal
- **DefaultValue**: -1
- **ParameterValue**: Decimal
- **PipelineInput**: false
- **Position**: 9
- **Required**: false
### ReasonCode


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 10
- **Required**: false
### SeasonCode


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 11
- **Required**: false
### StatusCode


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 12
- **Required**: false
### TransportationDate


- **Type**: DateTime
- **ParameterValue**: DateTime
- **PipelineInput**: false
- **Position**: 13
- **Required**: false
### TransportationStatusCode


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 14
- **Required**: false
### CareerPathwayCode


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 15
- **Required**: false
### Comment


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 16
- **Required**: false
## Examples 


###  Example 1 
```PowerShell
Add-AeriesActivity -SchoolCode 994 -StudentID 99400001 -TypeCode "1" -DateEntered "2021-10-26" -Comment "This was added via PowerShell!"
```

This will create an Activity in Aeries for StudentID 99400001 at SchoolCode 994











## [Add-AeriesAlternateCourseRequest]
## Synopsis
Add an Alternate Course Request to Aeries 

## Syntax
```PowerShell
Add-AeriesAlternateCourseRequest [-SchoolCode] <Int16> [-StudentID] <Int32> [-CourseNumber] <String> [[-RelativePrioritySortOrder] <Int32>] [<CommonParameters>]
```
## Description
The Add-AeriesAlternateCourseRequest cmdlet is used to add an Alternate Course Request in Aeries for a given StudentID and SchoolCode

## Parameters
### SchoolCode


- **Type**: Int16
- **DefaultValue**: 0
- **ParameterValue**: Int16
- **PipelineInput**: false
- **Position**: 1
- **Required**: true
### StudentID


- **Type**: Int32
- **DefaultValue**: 0
- **ParameterValue**: Int32
- **PipelineInput**: false
- **Position**: 2
- **Required**: true
### CourseNumber


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 3
- **Required**: true
### RelativePrioritySortOrder


- **Type**: Int32
- **DefaultValue**: -1
- **ParameterValue**: Int32
- **PipelineInput**: false
- **Position**: 4
- **Required**: false
## Examples 


###  Example 1 
```PowerShell
Add-AeriesAlternateCourseRequest -SchoolCode 994 -StudentID 99400001 -CourseNumber "123456"
```

This will create an Alternate Course Request in Aeries for StudentID 99400001 at SchoolCode 994 with Course Number 123456











## [Add-AeriesAuthorization]
## Synopsis
Add a new Authorization in Aeries 

## Syntax
```PowerShell
Add-AeriesAuthorization [-SchoolCode] <Int16> [-StudentID] <Int32> [[-DateEntered] <DateTime>] [[-TypeCode] <String>] [[-MiscCode] <String>] [[-StatusCode] <String>] 
[[-StatusDate] <DateTime>] [[-EffectiveEndDate] <DateTime>] [[-Comment] <String>] [[-TestAdministration] <String>] [[-Source] <String>] [<CommonParameters>]
```
## Description
The Add-AeriesAuthorization cmdlet is used to add an Authorization in Aeries

## Parameters
### SchoolCode


- **Type**: Int16
- **DefaultValue**: 0
- **ParameterValue**: Int16
- **PipelineInput**: false
- **Position**: 1
- **Required**: true
### StudentID


- **Type**: Int32
- **DefaultValue**: 0
- **ParameterValue**: Int32
- **PipelineInput**: false
- **Position**: 2
- **Required**: true
### DateEntered


- **Type**: DateTime
- **ParameterValue**: DateTime
- **PipelineInput**: false
- **Position**: 3
- **Required**: false
### TypeCode


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 4
- **Required**: false
### MiscCode


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 5
- **Required**: false
### StatusCode


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 6
- **Required**: false
### StatusDate


- **Type**: DateTime
- **ParameterValue**: DateTime
- **PipelineInput**: false
- **Position**: 7
- **Required**: false
### EffectiveEndDate


- **Type**: DateTime
- **ParameterValue**: DateTime
- **PipelineInput**: false
- **Position**: 8
- **Required**: false
### Comment


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 9
- **Required**: false
### TestAdministration


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 10
- **Required**: false
### Source


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 11
- **Required**: false
## Examples 


###  Example 1 
```PowerShell
Add-AeriesAuthorization -SchoolCode 994 -StudentID 99400001 -Comment "This was added with PowerShell"
```

This will add an Authorization to Aeries











## [Add-AeriesContact]
## Synopsis
Add a Contact to Aeries 

## Syntax
```PowerShell
Add-AeriesContact [-StudentID] <Int32> [[-MailingName] <String>] [[-NamePrefix] <String>] [[-FirstName] <String>] [[-LastName] <String>] [[-MiddleName] <String>] 
[[-NameSuffix] <String>] [[-Address] <String>] [[-AddressCity] <String>] [[-AddressState] <String>] [[-AddressZip] <String>] [[-AddressZipExt] <String>] 
[[-RelationshipToStudentCode] <String>] [[-HomePhone] <String>] [[-WorkPhone] <String>] [[-WorkPhoneExt] <String>] [[-CellPhone] <String>] [[-EmailAddress] <String>] 
[[-ContactOrder] <Int32>] [[-MiscCode] <String>] [[-PrimaryContact] <Boolean>] [[-MailTagCode] <String>] [[-AccessToPortal] <Boolean>] [[-LivesWithStudentIndicator] 
<Boolean>] [<CommonParameters>]
```
## Description
The Add-AeriesContact cmdlet is used to create a Contact in Aeries for a given StudentID

## Parameters
### StudentID


- **Type**: Int32
- **DefaultValue**: 0
- **ParameterValue**: Int32
- **PipelineInput**: false
- **Position**: 1
- **Required**: true
### MailingName


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 2
- **Required**: false
### NamePrefix


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 3
- **Required**: false
### FirstName


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 4
- **Required**: false
### LastName


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 5
- **Required**: false
### MiddleName


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 6
- **Required**: false
### NameSuffix


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 7
- **Required**: false
### Address


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 8
- **Required**: false
### AddressCity


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 9
- **Required**: false
### AddressState


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 10
- **Required**: false
### AddressZip


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 11
- **Required**: false
### AddressZipExt


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 12
- **Required**: false
### RelationshipToStudentCode


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 13
- **Required**: false
### HomePhone


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 14
- **Required**: false
### WorkPhone


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 15
- **Required**: false
### WorkPhoneExt


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 16
- **Required**: false
### CellPhone


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 17
- **Required**: false
### EmailAddress


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 18
- **Required**: false
### ContactOrder


- **Type**: Int32
- **DefaultValue**: -1
- **ParameterValue**: Int32
- **PipelineInput**: false
- **Position**: 19
- **Required**: false
### MiscCode


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 20
- **Required**: false
### PrimaryContact


- **Type**: Boolean
- **DefaultValue**: False
- **ParameterValue**: Boolean
- **PipelineInput**: false
- **Position**: 21
- **Required**: false
### MailTagCode


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 22
- **Required**: false
### AccessToPortal


- **Type**: Boolean
- **DefaultValue**: False
- **ParameterValue**: Boolean
- **PipelineInput**: false
- **Position**: 23
- **Required**: false
### LivesWithStudentIndicator


- **Type**: Boolean
- **DefaultValue**: False
- **ParameterValue**: Boolean
- **PipelineInput**: false
- **Position**: 24
- **Required**: false
## Examples 


###  Example 1 
```PowerShell
Add-AeriesContact -StudentID 99400001 -FirstName "Aeries" -LastName "Software"
```

This will create a Contact in Aeries for StudentID 99400001











## [Add-AeriesCourseRequest]
## Synopsis
Add a Course Request to Aeries 

## Syntax
```PowerShell
Add-AeriesCourseRequest [-SchoolCode] <Int16> [-StudentID] <Int32> [[-SectionNumber] <Int16>] [-CourseNumber] <String> [[-PreferredTeacherNumber] <Int16>] 
[[-PreferredStaffID] <Int32>] [[-RejectCode] <String>] [[-AlternateTag] <String>] [[-ActualPrimaryCourseID] <String>] [[-PermanentLockCode] <String>] 
[[-AlternateCourseRequestReferences] <Int16[]>] [<CommonParameters>]
```
## Description
The Add-AeriesCourseRequest cmdlet is used to add a Course Request in Aeries for a given StudentID and SchoolCode

## Parameters
### SchoolCode


- **Type**: Int16
- **DefaultValue**: 0
- **ParameterValue**: Int16
- **PipelineInput**: false
- **Position**: 1
- **Required**: true
### StudentID


- **Type**: Int32
- **DefaultValue**: 0
- **ParameterValue**: Int32
- **PipelineInput**: false
- **Position**: 2
- **Required**: true
### SectionNumber


- **Type**: Int16
- **DefaultValue**: -1
- **ParameterValue**: Int16
- **PipelineInput**: false
- **Position**: 3
- **Required**: false
### CourseNumber


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 4
- **Required**: true
### PreferredTeacherNumber


- **Type**: Int16
- **DefaultValue**: -1
- **ParameterValue**: Int16
- **PipelineInput**: false
- **Position**: 5
- **Required**: false
### PreferredStaffID


- **Type**: Int32
- **DefaultValue**: -1
- **ParameterValue**: Int32
- **PipelineInput**: false
- **Position**: 6
- **Required**: false
### RejectCode


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 7
- **Required**: false
### AlternateTag


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 8
- **Required**: false
### ActualPrimaryCourseID


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 9
- **Required**: false
### PermanentLockCode


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 10
- **Required**: false
### AlternateCourseRequestReferences


- **Type**: Int16[]
- **ParameterValue**: Int16[]
- **PipelineInput**: false
- **Position**: 11
- **Required**: false
## Examples 


###  Example 1 
```PowerShell
Add-AeriesCourseRequest -SchoolCode 994 -StudentID 99400001 -CourseNumber "123456"
```

This will create a Course Request in Aeries for StudentID 99400001 at SchoolCode 994 with Course Number 123456











## [Add-AeriesGradebookAssignment]
## Synopsis
Add a new Gradbook Assignment in Aeries 

## Syntax
```PowerShell
Add-AeriesGradebookAssignment [-GradebookNumber] <Int32> [-Description] <String> [[-AssignmentCategoryCode] <String>] [[-DateAssigned] <DateTime>] [[-DateDue] 
<DateTime>] [[-NumberCorrectPossible] <Decimal>] [[-PointsPossible] <Decimal>] [[-Comment] <String>] [[-FormativeSummativeIndicator] <String>] [[-RubricAssignment] 
<Boolean>] [[-ExternalID] <String>] [[-CreateInLinkedGradebooksToo] <Boolean>] [<CommonParameters>]
```
## Description
The Add-AeriesGradebookAssignment cmdlet is used to add a Gradebook Assignment in Aeries

## Parameters
### GradebookNumber


- **Type**: Int32
- **DefaultValue**: 0
- **ParameterValue**: Int32
- **PipelineInput**: false
- **Position**: 1
- **Required**: true
### Description


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 2
- **Required**: true
### AssignmentCategoryCode


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 3
- **Required**: false
### DateAssigned


- **Type**: DateTime
- **ParameterValue**: DateTime
- **PipelineInput**: false
- **Position**: 4
- **Required**: false
### DateDue


- **Type**: DateTime
- **ParameterValue**: DateTime
- **PipelineInput**: false
- **Position**: 5
- **Required**: false
### NumberCorrectPossible


- **Type**: Decimal
- **DefaultValue**: -1
- **ParameterValue**: Decimal
- **PipelineInput**: false
- **Position**: 6
- **Required**: false
### PointsPossible


- **Type**: Decimal
- **DefaultValue**: -1
- **ParameterValue**: Decimal
- **PipelineInput**: false
- **Position**: 7
- **Required**: false
### Comment


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 8
- **Required**: false
### FormativeSummativeIndicator


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 9
- **Required**: false
### RubricAssignment


- **Type**: Boolean
- **DefaultValue**: False
- **ParameterValue**: Boolean
- **PipelineInput**: false
- **Position**: 10
- **Required**: false
### ExternalID


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 11
- **Required**: false
### CreateInLinkedGradebooksToo


- **Type**: Boolean
- **DefaultValue**: True
- **ParameterValue**: Boolean
- **PipelineInput**: false
- **Position**: 12
- **Required**: false
## Examples 


###  Example 1 
```PowerShell
Add-AeriesGradebookAssignment -GradebookNumber 123456 -Description "Assignment created from PowerShell"
```

This will add a Gradebook Assignment to Aeries











## [Add-AeriesSchedulingSection]
## Synopsis
Add a new Gradbook Assignment in Aeries 

## Syntax
```PowerShell
Add-AeriesGradebookAssignment [-GradebookNumber] <Int32> [-Description] <String> [[-AssignmentCategoryCode] <String>] [[-DateAssigned] <DateTime>] [[-DateDue] 
<DateTime>] [[-NumberCorrectPossible] <Decimal>] [[-PointsPossible] <Decimal>] [[-Comment] <String>] [[-FormativeSummativeIndicator] <String>] [[-RubricAssignment] 
<Boolean>] [[-ExternalID] <String>] [[-CreateInLinkedGradebooksToo] <Boolean>] [<CommonParameters>]
```
## Description
The Add-AeriesGradebookAssignment cmdlet is used to add a Gradebook Assignment in Aeries

## Parameters
### GradebookNumber


- **Type**: Int32
- **DefaultValue**: 0
- **ParameterValue**: Int32
- **PipelineInput**: false
- **Position**: 1
- **Required**: true
### Description


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 2
- **Required**: true
### AssignmentCategoryCode


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 3
- **Required**: false
### DateAssigned


- **Type**: DateTime
- **ParameterValue**: DateTime
- **PipelineInput**: false
- **Position**: 4
- **Required**: false
### DateDue


- **Type**: DateTime
- **ParameterValue**: DateTime
- **PipelineInput**: false
- **Position**: 5
- **Required**: false
### NumberCorrectPossible


- **Type**: Decimal
- **DefaultValue**: -1
- **ParameterValue**: Decimal
- **PipelineInput**: false
- **Position**: 6
- **Required**: false
### PointsPossible


- **Type**: Decimal
- **DefaultValue**: -1
- **ParameterValue**: Decimal
- **PipelineInput**: false
- **Position**: 7
- **Required**: false
### Comment


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 8
- **Required**: false
### FormativeSummativeIndicator


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 9
- **Required**: false
### RubricAssignment


- **Type**: Boolean
- **DefaultValue**: False
- **ParameterValue**: Boolean
- **PipelineInput**: false
- **Position**: 10
- **Required**: false
### ExternalID


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 11
- **Required**: false
### CreateInLinkedGradebooksToo


- **Type**: Boolean
- **DefaultValue**: True
- **ParameterValue**: Boolean
- **PipelineInput**: false
- **Position**: 12
- **Required**: false
## Examples 


###  Example 1 
```PowerShell
Add-AeriesGradebookAssignment -GradebookNumber 123456 -Description "Assignment created from PowerShell"
```

This will add a Gradebook Assignment to Aeries











## [Add-AeriesStaff]
## Synopsis
Add a new Staff in Aeries 

## Syntax
```PowerShell
Add-AeriesStaff [[-StaffID] <Int32>] [[-FirstName] <String>] [[-LastName] <String>] [[-MiddleName] <String>] [[-BirthYear] <Int16>] [[-BirthDate] <DateTime>] 
[[-FullTimePercentage] <Int16>] [[-HireDate] <DateTime>] [[-LeaveDate] <DateTime>] [[-InactiveStatusCode] <String>] [[-StateEducatorID] <String>] [[-EmailAddress] 
<String>] [[-PrimaryAeriesSchool] <Int16>] [[-NetworkLoginID] <String>] [[-AlternateEmailAddress] <String>] [[-HumanResourcesSystemID] <String>] [[-CellPhone] <String>] 
[[-Title] <String>] [[-Gender] <String>] [[-EducationLevelCode] <String>] [[-EthnicityCode] <String>] [[-RaceCode1] <String>] [[-RaceCode2] <String>] [[-RaceCode3] 
<String>] [[-RaceCode4] <String>] [[-RaceCode5] <String>] [[-PositionStatusCode] <String>] [[-TotalYearsOfEduService] <Int16>] [[-TotalYearsInThisDistrict] <Int16>] 
[[-PreviousLastName] <String>] [[-PreviousFirstName] <String>] [[-PreviousMiddleName] <String>] [[-NameSuffix] <String>] [[-Address] <String>] [[-AddressCity] <String>] 
[[-AddressState] <String>] [[-AddressZipCode] <String>] [[-AddressZipExt] <String>] [[-HomePhone] <String>] [[-EmergencyContactName] <String>] [[-EmergencyContactPhone] 
<String>] [<CommonParameters>]
```
## Description
The Add-AeriesStaff cmdlet is used to add a Staff in Aeries
No fields are technically required other than StaffID depending on if "auto-generate new staff IDs" is enabled

## Parameters
### StaffID


- **Type**: Int32
- **DefaultValue**: -1
- **ParameterValue**: Int32
- **PipelineInput**: false
- **Position**: 1
- **Required**: false
### FirstName


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 2
- **Required**: false
### LastName


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 3
- **Required**: false
### MiddleName


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 4
- **Required**: false
### BirthYear


- **Type**: Int16
- **DefaultValue**: -1
- **ParameterValue**: Int16
- **PipelineInput**: false
- **Position**: 5
- **Required**: false
### BirthDate


- **Type**: DateTime
- **ParameterValue**: DateTime
- **PipelineInput**: false
- **Position**: 6
- **Required**: false
### FullTimePercentage


- **Type**: Int16
- **DefaultValue**: -1
- **ParameterValue**: Int16
- **PipelineInput**: false
- **Position**: 7
- **Required**: false
### HireDate


- **Type**: DateTime
- **ParameterValue**: DateTime
- **PipelineInput**: false
- **Position**: 8
- **Required**: false
### LeaveDate


- **Type**: DateTime
- **ParameterValue**: DateTime
- **PipelineInput**: false
- **Position**: 9
- **Required**: false
### InactiveStatusCode


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 10
- **Required**: false
### StateEducatorID


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 11
- **Required**: false
### EmailAddress


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 12
- **Required**: false
### PrimaryAeriesSchool


- **Type**: Int16
- **DefaultValue**: -1
- **ParameterValue**: Int16
- **PipelineInput**: false
- **Position**: 13
- **Required**: false
### NetworkLoginID


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 14
- **Required**: false
### AlternateEmailAddress


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 15
- **Required**: false
### HumanResourcesSystemID


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 16
- **Required**: false
### CellPhone


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 17
- **Required**: false
### Title


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 18
- **Required**: false
### Gender


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 19
- **Required**: false
### EducationLevelCode


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 20
- **Required**: false
### EthnicityCode


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 21
- **Required**: false
### RaceCode1


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 22
- **Required**: false
### RaceCode2


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 23
- **Required**: false
### RaceCode3


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 24
- **Required**: false
### RaceCode4


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 25
- **Required**: false
### RaceCode5


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 26
- **Required**: false
### PositionStatusCode


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 27
- **Required**: false
### TotalYearsOfEduService


- **Type**: Int16
- **DefaultValue**: -1
- **ParameterValue**: Int16
- **PipelineInput**: false
- **Position**: 28
- **Required**: false
### TotalYearsInThisDistrict


- **Type**: Int16
- **DefaultValue**: -1
- **ParameterValue**: Int16
- **PipelineInput**: false
- **Position**: 29
- **Required**: false
### PreviousLastName


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 30
- **Required**: false
### PreviousFirstName


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 31
- **Required**: false
### PreviousMiddleName


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 32
- **Required**: false
### NameSuffix


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 33
- **Required**: false
### Address


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 34
- **Required**: false
### AddressCity


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 35
- **Required**: false
### AddressState


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 36
- **Required**: false
### AddressZipCode


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 37
- **Required**: false
### AddressZipExt


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 38
- **Required**: false
### HomePhone


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 39
- **Required**: false
### EmergencyContactName


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 40
- **Required**: false
### EmergencyContactPhone


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 41
- **Required**: false
## Examples 


###  Example 1 
```PowerShell
Add-AeriesStaff -StaffID 1 -FirstName "Aeries" -LastName "Software"
```

This will add a Staff to Aeries











## [Add-AeriesStaffAssignment]
## Synopsis
Add a Staff Assignment in Aeries 

## Syntax
```PowerShell
Add-AeriesStaffAssignment [-StaffID] <Int32> [-AssignmentType] <String> [[-JobClassification] <String>] [[-FullTimePercentage] <Double>] 
[[-NonClassroomBasedJobAssignment1] <String>] [[-NonClassroomBasedJobAssignment2] <String>] [[-NonClassroomBasedJobAssignment3] <String>] 
[[-NonClassroomBasedJobAssignment4] <String>] [[-NonClassroomBasedJobAssignment5] <String>] [[-NonClassroomBasedJobAssignment6] <String>] 
[[-NonClassroomBasedJobAssignment7] <String>] [[-SchoolCode] <Int16>] [[-StartDate] <DateTime>] [[-EndDate] <DateTime>] [<CommonParameters>]
```
## Description
The Add-AeriesStaffAssignment cmdlet is used to create a Staff Assignment in Aeries

## Parameters
### StaffID


- **Type**: Int32
- **DefaultValue**: 0
- **ParameterValue**: Int32
- **PipelineInput**: false
- **Position**: 1
- **Required**: true
### AssignmentType


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 2
- **Required**: true
### JobClassification

If the passed in value is blank or null, accept it 
Classified can have up to 3 character codes 
Certificated can have up to 2 character codes





- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 3
- **Required**: false
### FullTimePercentage


- **Type**: Double
- **DefaultValue**: -1
- **ParameterValue**: Double
- **PipelineInput**: false
- **Position**: 4
- **Required**: false
### NonClassroomBasedJobAssignment1


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 5
- **Required**: false
### NonClassroomBasedJobAssignment2


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 6
- **Required**: false
### NonClassroomBasedJobAssignment3


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 7
- **Required**: false
### NonClassroomBasedJobAssignment4


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 8
- **Required**: false
### NonClassroomBasedJobAssignment5


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 9
- **Required**: false
### NonClassroomBasedJobAssignment6


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 10
- **Required**: false
### NonClassroomBasedJobAssignment7


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 11
- **Required**: false
### SchoolCode


- **Type**: Int16
- **DefaultValue**: -1
- **ParameterValue**: Int16
- **PipelineInput**: false
- **Position**: 12
- **Required**: false
### StartDate


- **Type**: DateTime
- **ParameterValue**: DateTime
- **PipelineInput**: false
- **Position**: 13
- **Required**: false
### EndDate


- **Type**: DateTime
- **ParameterValue**: DateTime
- **PipelineInput**: false
- **Position**: 14
- **Required**: false
## Examples 


###  Example 1 
```PowerShell
Add-AeriesStaffAssignment -StaffID 1 -AssignmentType "classified"
```

This will create a Staff Assignment for Staff ID 1 with an Assignment Type of "classified" in Aeries











## [Add-AeriesStudent]
## Synopsis
Add a new Student in Aeries 

## Syntax
```PowerShell
Add-AeriesStudent [-SchoolCode] <Int16> [[-LastName] <String>] [[-FirstName] <String>] [[-MiddleName] <String>] [[-NameSuffix] <String>] [[-Gender] <String>] [[-Grade] 
<String>] [[-NextGrade] <String>] [[-NextSchool] <Int16>] [[-BirthDate] <DateTime>] [[-InactiveStatusCode] <String>] [[-HomePhone] <String>] [[-HomeLanguageCode] 
<String>] [[-CorrespondanceLanguageCode] <String>] [[-LanguageFluencyCode] <String>] [[-EthnicityCode] <String>] [[-Race1Code] <String>] [[-Race2Code] <String>] 
[[-Race3Code] <String>] [[-Race4Code] <String>] [[-Race5Code] <String>] [[-LastSchool] <Int16>] [[-ResidenceSchool] <Int16>] [[-NextResidenceSchool] <Int16>] 
[[-SchoolEnterDate] <DateTime>] [[-DistrictEnterDate] <DateTime>] [[-BirthCity] <String>] [[-BirthStateCode] <String>] [[-BirthCountryCode] <String>] 
[[-ParentEdLevelCode] <String>] [[-ParentGuardianName] <String>] [[-MailingAddress] <String>] [[-MailingAddressCity] <String>] [[-MailingAddressState] <String>] 
[[-MailingAddressZipCode] <String>] [[-MailingAddressZipExt] <String>] [[-ResidenceAddress] <String>] [[-ResidenceAddressCity] <String>] [[-ResidenceAddressState] 
<String>] [[-ResidenceAddressZipCode] <String>] [[-ResidenceAddressZipExt] <String>] [[-HomeLanguageSurveyFirstLanguageCode] <String>] 
[[-HomeLanguageSurveyPrimaryLanguageCode] <String>] [[-HomeLanguageSurveyHomeLanguageCode] <String>] [[-HomeLanguageSurveyAdultLanguageCode] <String>] [[-USEnterDate] 
<DateTime>] [[-USSchoolEnterDate] <DateTime>] [[-UserCode1] <String>] [[-UserCode2] <String>] [[-UserCode3] <String>] [[-UserCode4] <String>] [[-UserCode5] <String>] 
[[-UserCode6] <String>] [[-UserCode7] <String>] [[-UserCode8] <String>] [[-UserCode9] <String>] [[-UserCode10] <String>] [[-UserCode11] <String>] [[-UserCode12] 
<String>] [[-UserCode13] <String>] [<CommonParameters>]
```
## Description
The Add-AeriesStudent cmdlet is used to add a Student for a specific School in Aeries
No fields are technically required other than SchoolCode, but the more you provide the more accurate it will be immediately

## Parameters
### SchoolCode


- **Type**: Int16
- **DefaultValue**: 0
- **ParameterValue**: Int16
- **PipelineInput**: false
- **Position**: 1
- **Required**: true
### LastName


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 2
- **Required**: false
### FirstName


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 3
- **Required**: false
### MiddleName


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 4
- **Required**: false
### NameSuffix


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 5
- **Required**: false
### Gender


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 6
- **Required**: false
### Grade


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 7
- **Required**: false
### NextGrade


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 8
- **Required**: false
### NextSchool


- **Type**: Int16
- **DefaultValue**: -1
- **ParameterValue**: Int16
- **PipelineInput**: false
- **Position**: 9
- **Required**: false
### BirthDate


- **Type**: DateTime
- **ParameterValue**: DateTime
- **PipelineInput**: false
- **Position**: 10
- **Required**: false
### InactiveStatusCode


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 11
- **Required**: false
### HomePhone


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 12
- **Required**: false
### HomeLanguageCode


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 13
- **Required**: false
### CorrespondanceLanguageCode


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 14
- **Required**: false
### LanguageFluencyCode


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 15
- **Required**: false
### EthnicityCode


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 16
- **Required**: false
### Race1Code


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 17
- **Required**: false
### Race2Code


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 18
- **Required**: false
### Race3Code


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 19
- **Required**: false
### Race4Code


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 20
- **Required**: false
### Race5Code


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 21
- **Required**: false
### LastSchool


- **Type**: Int16
- **DefaultValue**: -1
- **ParameterValue**: Int16
- **PipelineInput**: false
- **Position**: 22
- **Required**: false
### ResidenceSchool


- **Type**: Int16
- **DefaultValue**: -1
- **ParameterValue**: Int16
- **PipelineInput**: false
- **Position**: 23
- **Required**: false
### NextResidenceSchool


- **Type**: Int16
- **DefaultValue**: -1
- **ParameterValue**: Int16
- **PipelineInput**: false
- **Position**: 24
- **Required**: false
### SchoolEnterDate


- **Type**: DateTime
- **ParameterValue**: DateTime
- **PipelineInput**: false
- **Position**: 25
- **Required**: false
### DistrictEnterDate


- **Type**: DateTime
- **ParameterValue**: DateTime
- **PipelineInput**: false
- **Position**: 26
- **Required**: false
### BirthCity


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 27
- **Required**: false
### BirthStateCode


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 28
- **Required**: false
### BirthCountryCode


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 29
- **Required**: false
### ParentEdLevelCode


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 30
- **Required**: false
### ParentGuardianName


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 31
- **Required**: false
### MailingAddress


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 32
- **Required**: false
### MailingAddressCity


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 33
- **Required**: false
### MailingAddressState


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 34
- **Required**: false
### MailingAddressZipCode


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 35
- **Required**: false
### MailingAddressZipExt


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 36
- **Required**: false
### ResidenceAddress


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 37
- **Required**: false
### ResidenceAddressCity


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 38
- **Required**: false
### ResidenceAddressState


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 39
- **Required**: false
### ResidenceAddressZipCode


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 40
- **Required**: false
### ResidenceAddressZipExt


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 41
- **Required**: false
### HomeLanguageSurveyFirstLanguageCode


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 42
- **Required**: false
### HomeLanguageSurveyPrimaryLanguageCode


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 43
- **Required**: false
### HomeLanguageSurveyHomeLanguageCode


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 44
- **Required**: false
### HomeLanguageSurveyAdultLanguageCode


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 45
- **Required**: false
### USEnterDate


- **Type**: DateTime
- **ParameterValue**: DateTime
- **PipelineInput**: false
- **Position**: 46
- **Required**: false
### USSchoolEnterDate


- **Type**: DateTime
- **ParameterValue**: DateTime
- **PipelineInput**: false
- **Position**: 47
- **Required**: false
### UserCode1


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 48
- **Required**: false
### UserCode2


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 49
- **Required**: false
### UserCode3


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 50
- **Required**: false
### UserCode4


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 51
- **Required**: false
### UserCode5


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 52
- **Required**: false
### UserCode6


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 53
- **Required**: false
### UserCode7


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 54
- **Required**: false
### UserCode8


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 55
- **Required**: false
### UserCode9


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 56
- **Required**: false
### UserCode10


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 57
- **Required**: false
### UserCode11


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 58
- **Required**: false
### UserCode12


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 59
- **Required**: false
### UserCode13


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 60
- **Required**: false
## Examples 


###  Example 1 
```PowerShell
Add-AeriesStudent -SchoolCode 994 -FirstName "Aeries" -LastName "Software"
```

This will add a student to the specific School Code in Aeries











## [Edit-AeriesActivity]
## Synopsis
Edit an Activity/Award to Aeries 

## Syntax
```PowerShell
Edit-AeriesActivity [-SchoolCode] <Int16> [-StudentID] <Int32> [[-Sequence] <Int16>] [[-DateEntered] <DateTime>] [[-TypeCode] <String>] [[-ActivityOrAwardCode] 
<String>] [[-Name] <String>] [[-StartDate] <DateTime>] [[-EndDate] <DateTime>] [[-Hours] <Decimal>] [[-ReasonCode] <String>] [[-SeasonCode] <String>] [[-StatusCode] 
<String>] [[-TransportationDate] <DateTime>] [[-TransportationStatusCode] <String>] [[-CareerPathwayCode] <String>] [[-Comment] <String>] [<CommonParameters>]
```
## Description
The Edit-AeriesActivity cmdlet is used to edit or create an Activity/Award in Aeries for a given StudentID, SchoolCode and Sequence

## Parameters
### SchoolCode


- **Type**: Int16
- **DefaultValue**: 0
- **ParameterValue**: Int16
- **PipelineInput**: false
- **Position**: 1
- **Required**: true
### StudentID


- **Type**: Int32
- **DefaultValue**: 0
- **ParameterValue**: Int32
- **PipelineInput**: false
- **Position**: 2
- **Required**: true
### Sequence


- **Type**: Int16
- **DefaultValue**: 0
- **ParameterValue**: Int16
- **PipelineInput**: false
- **Position**: 3
- **Required**: false
### DateEntered


- **Type**: DateTime
- **ParameterValue**: DateTime
- **PipelineInput**: false
- **Position**: 4
- **Required**: false
### TypeCode


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 5
- **Required**: false
### ActivityOrAwardCode


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 6
- **Required**: false
### Name


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 7
- **Required**: false
### StartDate


- **Type**: DateTime
- **ParameterValue**: DateTime
- **PipelineInput**: false
- **Position**: 8
- **Required**: false
### EndDate


- **Type**: DateTime
- **ParameterValue**: DateTime
- **PipelineInput**: false
- **Position**: 9
- **Required**: false
### Hours


- **Type**: Decimal
- **DefaultValue**: -1
- **ParameterValue**: Decimal
- **PipelineInput**: false
- **Position**: 10
- **Required**: false
### ReasonCode


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 11
- **Required**: false
### SeasonCode


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 12
- **Required**: false
### StatusCode


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 13
- **Required**: false
### TransportationDate


- **Type**: DateTime
- **ParameterValue**: DateTime
- **PipelineInput**: false
- **Position**: 14
- **Required**: false
### TransportationStatusCode


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 15
- **Required**: false
### CareerPathwayCode


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 16
- **Required**: false
### Comment


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 17
- **Required**: false
## Examples 


###  Example 1 
```PowerShell
Edit-AeriesActivity -SchoolCode 994 -StudentID 99400001 -Sequence 1 -TypeCode "1" -DateEntered "2021-10-26" -Comment "This was added via PowerShell!"
```

This will edit or create an Activity in Aeries for StudentID 99400001 at SchoolCode 994 with Sequence 1











## [Edit-AeriesAddress]
## Synopsis
Edit a Students Address in Aeries 

## Syntax
```PowerShell
Edit-AeriesAddress [-StudentID] <Int32> [-UpdateType] <String> [[-EffectiveStartDate] <DateTime>] [[-MailingAddress] <String>] [[-MailingAddressCity] <String>] 
[[-MailingAddressState] <String>] [[-MailingAddressZipCode] <String>] [[-MailingAddressZipExt] <String>] [[-ResidenceAddress] <String>] [[-ResidenceAddressCity] 
<String>] [[-ResidenceAddressState] <String>] [[-ResidenceAddressZipCode] <String>] [[-ResidenceAddressZipExt] <String>] [<CommonParameters>]
```
## Description
The Edit-AeriesAddress cmdlet is used to edit a Students Address in Aeries
If UpdateType is "Change", an EffectiveStartDate must be specified. If one is not specified, the current datetime will be used

## Parameters
### StudentID


- **Type**: Int32
- **DefaultValue**: 0
- **ParameterValue**: Int32
- **PipelineInput**: false
- **Position**: 1
- **Required**: true
### UpdateType


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 2
- **Required**: true
### EffectiveStartDate


- **Type**: DateTime
- **DefaultValue**: (Get-Date)
- **ParameterValue**: DateTime
- **PipelineInput**: false
- **Position**: 3
- **Required**: false
### MailingAddress


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 4
- **Required**: false
### MailingAddressCity


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 5
- **Required**: false
### MailingAddressState


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 6
- **Required**: false
### MailingAddressZipCode


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 7
- **Required**: false
### MailingAddressZipExt


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 8
- **Required**: false
### ResidenceAddress


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 9
- **Required**: false
### ResidenceAddressCity


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 10
- **Required**: false
### ResidenceAddressState


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 11
- **Required**: false
### ResidenceAddressZipCode


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 12
- **Required**: false
### ResidenceAddressZipExt


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 13
- **Required**: false
## Examples 


###  Example 1 
```PowerShell
Edit-AeriesAddress -StudentID 99400001 -UpdateType "Change" -MailingAddress "770 The City Dr S #6500" -MailingAddressCity "Orange" -MailingAddressState "CA" -MailingAddressZipCode "92868"
```

This will update Student ID 99400001 to have the Address of "770 The City Dr S #6500, Orange, CA 92868"











## [Edit-AeriesAlternateCourseRequest]
## Synopsis
Edit an Alternate Course Request to Aeries 

## Syntax
```PowerShell
Edit-AeriesAlternateCourseRequest [-SchoolCode] <Int16> [-StudentID] <Int32> [-Sequence] <Int16> [[-CourseNumber] <String>] [[-RelativePrioritySortOrder] <Int32>] 
[<CommonParameters>]
```
## Description
The Edit-AeriesAlternateCourseRequest cmdlet is used to edit an Alternate Course Request in Aeries for a given StudentID, SchoolCode and Sequence

## Parameters
### SchoolCode


- **Type**: Int16
- **DefaultValue**: 0
- **ParameterValue**: Int16
- **PipelineInput**: false
- **Position**: 1
- **Required**: true
### StudentID


- **Type**: Int32
- **DefaultValue**: 0
- **ParameterValue**: Int32
- **PipelineInput**: false
- **Position**: 2
- **Required**: true
### Sequence


- **Type**: Int16
- **DefaultValue**: 0
- **ParameterValue**: Int16
- **PipelineInput**: false
- **Position**: 3
- **Required**: true
### CourseNumber


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 4
- **Required**: false
### RelativePrioritySortOrder


- **Type**: Int32
- **DefaultValue**: -1
- **ParameterValue**: Int32
- **PipelineInput**: false
- **Position**: 5
- **Required**: false
## Examples 


###  Example 1 
```PowerShell
Edit-AeriesAlternateCourseRequest -SchoolCode 994 -StudentID 99400001 -Sequence 1 -CourseNumber "123456"
```

This will edit an Alternate Course Request in Aeries for StudentID 99400001 at SchoolCode 994 with Sequence 1











## [Edit-AeriesAuthorization]
## Synopsis
Edit an Authorization in Aeries 

## Syntax
```PowerShell
Edit-AeriesAuthorization [-SchoolCode] <Int16> [-StudentID] <Int32> [[-Sequence] <Int16>] [[-DateEntered] <DateTime>] [[-TypeCode] <String>] [[-MiscCode] <String>] 
[[-StatusCode] <String>] [[-StatusDate] <DateTime>] [[-EffectiveEndDate] <DateTime>] [[-Comment] <String>] [[-TestAdministration] <String>] [[-Source] <String>] 
[<CommonParameters>]
```
## Description
The Edit-AeriesAuthorization cmdlet is used to edit an Authorization in Aeries

## Parameters
### SchoolCode


- **Type**: Int16
- **DefaultValue**: 0
- **ParameterValue**: Int16
- **PipelineInput**: false
- **Position**: 1
- **Required**: true
### StudentID


- **Type**: Int32
- **DefaultValue**: 0
- **ParameterValue**: Int32
- **PipelineInput**: false
- **Position**: 2
- **Required**: true
### Sequence


- **Type**: Int16
- **DefaultValue**: 0
- **ParameterValue**: Int16
- **PipelineInput**: false
- **Position**: 3
- **Required**: false
### DateEntered


- **Type**: DateTime
- **ParameterValue**: DateTime
- **PipelineInput**: false
- **Position**: 4
- **Required**: false
### TypeCode


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 5
- **Required**: false
### MiscCode


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 6
- **Required**: false
### StatusCode


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 7
- **Required**: false
### StatusDate


- **Type**: DateTime
- **ParameterValue**: DateTime
- **PipelineInput**: false
- **Position**: 8
- **Required**: false
### EffectiveEndDate


- **Type**: DateTime
- **ParameterValue**: DateTime
- **PipelineInput**: false
- **Position**: 9
- **Required**: false
### Comment


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 10
- **Required**: false
### TestAdministration


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 11
- **Required**: false
### Source


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 12
- **Required**: false
## Examples 


###  Example 1 
```PowerShell
Edit-AeriesAuthorization -SchoolCode 994 -StudentID 99400001 -Sequence 1 -Comment "This was edited with PowerShell"
```

This will edit an Authorization in Aeries











## [Edit-AeriesContact]
## Synopsis
Edit a Contact in Aeries 

## Syntax
```PowerShell
Edit-AeriesContact [-StudentID] <Int32> [-Sequence] <Int16> [[-MailingName] <String>] [[-NamePrefix] <String>] [[-FirstName] <String>] [[-LastName] <String>] 
[[-MiddleName] <String>] [[-NameSuffix] <String>] [[-Address] <String>] [[-AddressCity] <String>] [[-AddressState] <String>] [[-AddressZip] <String>] [[-AddressZipExt] 
<String>] [[-RelationshipToStudentCode] <String>] [[-HomePhone] <String>] [[-WorkPhone] <String>] [[-WorkPhoneExt] <String>] [[-CellPhone] <String>] [[-EmailAddress] 
<String>] [[-ContactOrder] <Int32>] [[-MiscCode] <String>] [[-PrimaryContact] <Boolean>] [[-MailTagCode] <String>] [[-AccessToPortal] <Boolean>] 
[[-LivesWithStudentIndicator] <Boolean>] [<CommonParameters>]
```
## Description
The Edit-AeriesContact cmdlet is used to edit a Contact in Aeries for a given StudentID and Sequence Number

## Parameters
### StudentID


- **Type**: Int32
- **DefaultValue**: 0
- **ParameterValue**: Int32
- **PipelineInput**: false
- **Position**: 1
- **Required**: true
### Sequence


- **Type**: Int16
- **DefaultValue**: 0
- **ParameterValue**: Int16
- **PipelineInput**: false
- **Position**: 2
- **Required**: true
### MailingName


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 3
- **Required**: false
### NamePrefix


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 4
- **Required**: false
### FirstName


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 5
- **Required**: false
### LastName


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 6
- **Required**: false
### MiddleName


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 7
- **Required**: false
### NameSuffix


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 8
- **Required**: false
### Address


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 9
- **Required**: false
### AddressCity


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 10
- **Required**: false
### AddressState


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 11
- **Required**: false
### AddressZip


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 12
- **Required**: false
### AddressZipExt


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 13
- **Required**: false
### RelationshipToStudentCode


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 14
- **Required**: false
### HomePhone


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 15
- **Required**: false
### WorkPhone


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 16
- **Required**: false
### WorkPhoneExt


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 17
- **Required**: false
### CellPhone


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 18
- **Required**: false
### EmailAddress


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 19
- **Required**: false
### ContactOrder


- **Type**: Int32
- **DefaultValue**: -1
- **ParameterValue**: Int32
- **PipelineInput**: false
- **Position**: 20
- **Required**: false
### MiscCode


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 21
- **Required**: false
### PrimaryContact


- **Type**: Boolean
- **DefaultValue**: False
- **ParameterValue**: Boolean
- **PipelineInput**: false
- **Position**: 22
- **Required**: false
### MailTagCode


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 23
- **Required**: false
### AccessToPortal


- **Type**: Boolean
- **DefaultValue**: False
- **ParameterValue**: Boolean
- **PipelineInput**: false
- **Position**: 24
- **Required**: false
### LivesWithStudentIndicator


- **Type**: Boolean
- **DefaultValue**: False
- **ParameterValue**: Boolean
- **PipelineInput**: false
- **Position**: 25
- **Required**: false
## Examples 


###  Example 1 
```PowerShell
Edit-AeriesContact -StudentID 99400001 -Sequence 1 -FirstName "Aeries" -LastName "Software"
```

This will edit a Contact in Aeries for StudentID 99400001











## [Edit-AeriesCourseRequest]
## Synopsis
Edit a Course Request to Aeries 

## Syntax
```PowerShell
Edit-AeriesCourseRequest [-SchoolCode] <Int16> [-StudentID] <Int32> [-Sequence] <Int16> [[-SectionNumber] <Int16>] [-CourseNumber] <String> [[-PreferredTeacherNumber] 
<Int16>] [[-PreferredStaffID] <Int32>] [[-RejectCode] <String>] [[-AlternateTag] <String>] [[-ActualPrimaryCourseID] <String>] [[-PermanentLockCode] <String>] 
[[-AlternateCourseRequestReferences] <Int16[]>] [[-AlternateCourseRequestUpdateOptions] <String>] [<CommonParameters>]
```
## Description
The Edit-AeriesCourseRequest cmdlet is used to edit a Course Request in Aeries for a given StudentID, SchoolCode and Sequence

## Parameters
### SchoolCode


- **Type**: Int16
- **DefaultValue**: 0
- **ParameterValue**: Int16
- **PipelineInput**: false
- **Position**: 1
- **Required**: true
### StudentID


- **Type**: Int32
- **DefaultValue**: 0
- **ParameterValue**: Int32
- **PipelineInput**: false
- **Position**: 2
- **Required**: true
### Sequence


- **Type**: Int16
- **DefaultValue**: 0
- **ParameterValue**: Int16
- **PipelineInput**: false
- **Position**: 3
- **Required**: true
### SectionNumber


- **Type**: Int16
- **DefaultValue**: -1
- **ParameterValue**: Int16
- **PipelineInput**: false
- **Position**: 4
- **Required**: false
### CourseNumber


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 5
- **Required**: true
### PreferredTeacherNumber


- **Type**: Int16
- **DefaultValue**: -1
- **ParameterValue**: Int16
- **PipelineInput**: false
- **Position**: 6
- **Required**: false
### PreferredStaffID


- **Type**: Int32
- **DefaultValue**: -1
- **ParameterValue**: Int32
- **PipelineInput**: false
- **Position**: 7
- **Required**: false
### RejectCode


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 8
- **Required**: false
### AlternateTag


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 9
- **Required**: false
### ActualPrimaryCourseID


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 10
- **Required**: false
### PermanentLockCode


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 11
- **Required**: false
### AlternateCourseRequestReferences


- **Type**: Int16[]
- **ParameterValue**: Int16[]
- **PipelineInput**: false
- **Position**: 12
- **Required**: false
### AlternateCourseRequestUpdateOptions

Must provide either append or replace if providing AlternateCourseRequestReferences





- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 13
- **Required**: false
## Examples 


###  Example 1 
```PowerShell
Edit-AeriesCourseRequest -SchoolCode 994 -StudentID 99400001 -Sequence 1 -CourseNumber "123456"
```

This will edit a Course Request in Aeries for StudentID 99400001 at SchoolCode 994 with Sequence 1











## [Edit-AeriesGradebookAssignment]
## Synopsis
Edit a Gradbook Assignment in Aeries 

## Syntax
```PowerShell
Edit-AeriesGradebookAssignment -GradebookNumber <Int32> -AssignmentNumber <Int32> [-Description <String>] [-AssignmentCategoryCode <String>] [-DateAssigned <DateTime>] 
[-DateDue <DateTime>] [-NumberCorrectPossible <Decimal>] [-PointsPossible <Decimal>] [-GradingCompleted <Boolean>] [-Comment <String>] [-FormativeSummativeIndicator 
<String>] [-RubricAssignment <Boolean>] [-ExternalID <String>] [-UpdateLinkedGradebooksToo <Boolean>] [<CommonParameters>]

Edit-AeriesGradebookAssignment -UniqueID <String> [-Description <String>] [-AssignmentCategoryCode <String>] [-DateAssigned <DateTime>] [-DateDue <DateTime>] 
[-NumberCorrectPossible <Decimal>] [-PointsPossible <Decimal>] [-GradingCompleted <Boolean>] [-Comment <String>] [-FormativeSummativeIndicator <String>] 
[-RubricAssignment <Boolean>] [-ExternalID <String>] [-UpdateLinkedGradebooksToo <Boolean>] [<CommonParameters>]
```
## Description
The Edit-AeriesGradebookAssignment cmdlet is used to edit a Gradebook Assignment in Aeries

## Parameters
### GradebookNumber


- **Type**: Int32
- **DefaultValue**: 0
- **ParameterValue**: Int32
- **PipelineInput**: false
- **Position**: named
- **Required**: true
### AssignmentNumber


- **Type**: Int32
- **DefaultValue**: 0
- **ParameterValue**: Int32
- **PipelineInput**: false
- **Position**: named
- **Required**: true
### UniqueID


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: named
- **Required**: true
### Description


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: named
- **Required**: false
### AssignmentCategoryCode


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: named
- **Required**: false
### DateAssigned


- **Type**: DateTime
- **ParameterValue**: DateTime
- **PipelineInput**: false
- **Position**: named
- **Required**: false
### DateDue


- **Type**: DateTime
- **ParameterValue**: DateTime
- **PipelineInput**: false
- **Position**: named
- **Required**: false
### NumberCorrectPossible


- **Type**: Decimal
- **DefaultValue**: -1
- **ParameterValue**: Decimal
- **PipelineInput**: false
- **Position**: named
- **Required**: false
### PointsPossible


- **Type**: Decimal
- **DefaultValue**: -1
- **ParameterValue**: Decimal
- **PipelineInput**: false
- **Position**: named
- **Required**: false
### GradingCompleted


- **Type**: Boolean
- **DefaultValue**: -1
- **ParameterValue**: Boolean
- **PipelineInput**: false
- **Position**: named
- **Required**: false
### Comment


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: named
- **Required**: false
### FormativeSummativeIndicator


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: named
- **Required**: false
### RubricAssignment


- **Type**: Boolean
- **DefaultValue**: False
- **ParameterValue**: Boolean
- **PipelineInput**: false
- **Position**: named
- **Required**: false
### ExternalID


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: named
- **Required**: false
### UpdateLinkedGradebooksToo


- **Type**: Boolean
- **DefaultValue**: True
- **ParameterValue**: Boolean
- **PipelineInput**: false
- **Position**: named
- **Required**: false
## Examples 


###  Example 1 
```PowerShell
Edit-AeriesGradebookAssignment -GradebookNumber 123456 -AssignmentNumber 1 -Description "Assignment edited from PowerShell"
```

This will edit a Gradebook Assignment in Aeries











## [Edit-AeriesGradebookAssignmentScore]
## Synopsis
Edit a Gradbook Assignment in Aeries 

## Syntax
```PowerShell
Edit-AeriesGradebookAssignmentScore -GradebookNumber <Int32> -AssignmentNumber <Int32> -StudentID <Int32> [-NumberCorrect <Decimal>] [-DateCompleted <DateTime>] 
[-AeriesStandardID <String>] [-AcademicBenchmarkID <String>] [<CommonParameters>]

Edit-AeriesGradebookAssignmentScore -UniqueID <String> -StudentID <Int32> [-NumberCorrect <Decimal>] [-DateCompleted <DateTime>] [-AeriesStandardID <String>] 
[-AcademicBenchmarkID <String>] [<CommonParameters>]
```
## Description
The Edit-AeriesGradebookAssignmentScore cmdlet is used to edit a Gradebook Assignment Score for a particular Student ID in Aeries

## Parameters
### GradebookNumber


- **Type**: Int32
- **DefaultValue**: 0
- **ParameterValue**: Int32
- **PipelineInput**: false
- **Position**: named
- **Required**: true
### AssignmentNumber


- **Type**: Int32
- **DefaultValue**: 0
- **ParameterValue**: Int32
- **PipelineInput**: false
- **Position**: named
- **Required**: true
### UniqueID


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: named
- **Required**: true
### StudentID


- **Type**: Int32
- **DefaultValue**: 0
- **ParameterValue**: Int32
- **PipelineInput**: false
- **Position**: named
- **Required**: true
### NumberCorrect


- **Type**: Decimal
- **DefaultValue**: -1
- **ParameterValue**: Decimal
- **PipelineInput**: false
- **Position**: named
- **Required**: false
### DateCompleted


- **Type**: DateTime
- **ParameterValue**: DateTime
- **PipelineInput**: false
- **Position**: named
- **Required**: false
### AeriesStandardID


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: named
- **Required**: false
### AcademicBenchmarkID


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: named
- **Required**: false
## Examples 


###  Example 1 
```PowerShell
Edit-AeriesGradebookAssignmentScore -GradebookNumber 4366926 -AssignmentNumber 122 -StudentID 99400156 -NumberCorrect 5
```

This will edit a Gradebook Assignment Score for Student ID 99400156 in Gradebook 4366926 on Assignment 122 in Aeries











## [Edit-AeriesSchedulingSection]
## Synopsis
Edit a Gradbook Assignment in Aeries 

## Syntax
```PowerShell
Edit-AeriesGradebookAssignmentScore -GradebookNumber <Int32> -AssignmentNumber <Int32> -StudentID <Int32> [-NumberCorrect <Decimal>] [-DateCompleted <DateTime>] 
[-AeriesStandardID <String>] [-AcademicBenchmarkID <String>] [<CommonParameters>]

Edit-AeriesGradebookAssignmentScore -UniqueID <String> -StudentID <Int32> [-NumberCorrect <Decimal>] [-DateCompleted <DateTime>] [-AeriesStandardID <String>] 
[-AcademicBenchmarkID <String>] [<CommonParameters>]
```
## Description
The Edit-AeriesGradebookAssignmentScore cmdlet is used to edit a Gradebook Assignment Score for a particular Student ID in Aeries

## Parameters
### GradebookNumber


- **Type**: Int32
- **DefaultValue**: 0
- **ParameterValue**: Int32
- **PipelineInput**: false
- **Position**: named
- **Required**: true
### AssignmentNumber


- **Type**: Int32
- **DefaultValue**: 0
- **ParameterValue**: Int32
- **PipelineInput**: false
- **Position**: named
- **Required**: true
### UniqueID


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: named
- **Required**: true
### StudentID


- **Type**: Int32
- **DefaultValue**: 0
- **ParameterValue**: Int32
- **PipelineInput**: false
- **Position**: named
- **Required**: true
### NumberCorrect


- **Type**: Decimal
- **DefaultValue**: -1
- **ParameterValue**: Decimal
- **PipelineInput**: false
- **Position**: named
- **Required**: false
### DateCompleted


- **Type**: DateTime
- **ParameterValue**: DateTime
- **PipelineInput**: false
- **Position**: named
- **Required**: false
### AeriesStandardID


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: named
- **Required**: false
### AcademicBenchmarkID


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: named
- **Required**: false
## Examples 


###  Example 1 
```PowerShell
Edit-AeriesGradebookAssignmentScore -GradebookNumber 4366926 -AssignmentNumber 122 -StudentID 99400156 -NumberCorrect 5
```

This will edit a Gradebook Assignment Score for Student ID 99400156 in Gradebook 4366926 on Assignment 122 in Aeries











## [Edit-AeriesSchoolSupplemental]
## Synopsis
Edit a School Supplemental record for a Student in Aeries 

## Syntax
```PowerShell
Edit-AeriesSchoolSupplemental [-SchoolCode] <Int16> [-StudentNumber] <Int16> [[-ColumnCode] <String>] [[-NewValue] <String>] [<CommonParameters>]
```
## Description
The Edit-AeriesSchoolSupplemental cmdlet is used to edit School Supplemental Information in Aeries for a given StudentNumber at the SchoolCode

## Parameters
### SchoolCode


- **Type**: Int16
- **DefaultValue**: 0
- **ParameterValue**: Int16
- **PipelineInput**: false
- **Position**: 1
- **Required**: true
### StudentNumber


- **Type**: Int16
- **DefaultValue**: 0
- **ParameterValue**: Int16
- **PipelineInput**: false
- **Position**: 2
- **Required**: true
### ColumnCode


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 3
- **Required**: false
### NewValue


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 4
- **Required**: false
## Examples 


###  Example 1 
```PowerShell
Edit-AeriesSchoolSupplemental -SchoolCode 994 -StudentNumber 1 -ColumnCode "PI" -NewValue "XZ"
```

This will create an Activity in Aeries for StudentID 99400001 at SchoolCode 994











## [Edit-AeriesStaff]
## Synopsis
Edit a Staff in Aeries 

## Syntax
```PowerShell
Edit-AeriesStaff [-StaffID] <Int32> [[-FirstName] <String>] [[-LastName] <String>] [[-MiddleName] <String>] [[-BirthYear] <Int16>] [[-BirthDate] <DateTime>] 
[[-FullTimePercentage] <Int16>] [[-HireDate] <DateTime>] [[-LeaveDate] <DateTime>] [[-InactiveStatusCode] <String>] [[-StateEducatorID] <String>] [[-EmailAddress] 
<String>] [[-PrimaryAeriesSchool] <Int16>] [[-NetworkLoginID] <String>] [[-AlternateEmailAddress] <String>] [[-HumanResourcesSystemID] <String>] [[-CellPhone] <String>] 
[[-Title] <String>] [[-Gender] <String>] [[-EducationLevelCode] <String>] [[-EthnicityCode] <String>] [[-RaceCode1] <String>] [[-RaceCode2] <String>] [[-RaceCode3] 
<String>] [[-RaceCode4] <String>] [[-RaceCode5] <String>] [[-PositionStatusCode] <String>] [[-TotalYearsOfEduService] <Int16>] [[-TotalYearsInThisDistrict] <Int16>] 
[[-PreviousLastName] <String>] [[-PreviousFirstName] <String>] [[-PreviousMiddleName] <String>] [[-NameSuffix] <String>] [[-Address] <String>] [[-AddressCity] <String>] 
[[-AddressState] <String>] [[-AddressZipCode] <String>] [[-AddressZipExt] <String>] [[-HomePhone] <String>] [[-EmergencyContactName] <String>] [[-EmergencyContactPhone] 
<String>] [<CommonParameters>]
```
## Description
The Edit-AeriesStaff cmdlet is used to edit a Staff in Aeries
Except for StaffID, no fields are required

## Parameters
### StaffID


- **Type**: Int32
- **DefaultValue**: 0
- **ParameterValue**: Int32
- **PipelineInput**: false
- **Position**: 1
- **Required**: true
### FirstName


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 2
- **Required**: false
### LastName


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 3
- **Required**: false
### MiddleName


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 4
- **Required**: false
### BirthYear


- **Type**: Int16
- **DefaultValue**: -1
- **ParameterValue**: Int16
- **PipelineInput**: false
- **Position**: 5
- **Required**: false
### BirthDate


- **Type**: DateTime
- **ParameterValue**: DateTime
- **PipelineInput**: false
- **Position**: 6
- **Required**: false
### FullTimePercentage


- **Type**: Int16
- **DefaultValue**: -1
- **ParameterValue**: Int16
- **PipelineInput**: false
- **Position**: 7
- **Required**: false
### HireDate


- **Type**: DateTime
- **ParameterValue**: DateTime
- **PipelineInput**: false
- **Position**: 8
- **Required**: false
### LeaveDate


- **Type**: DateTime
- **ParameterValue**: DateTime
- **PipelineInput**: false
- **Position**: 9
- **Required**: false
### InactiveStatusCode


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 10
- **Required**: false
### StateEducatorID


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 11
- **Required**: false
### EmailAddress


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 12
- **Required**: false
### PrimaryAeriesSchool


- **Type**: Int16
- **DefaultValue**: -1
- **ParameterValue**: Int16
- **PipelineInput**: false
- **Position**: 13
- **Required**: false
### NetworkLoginID


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 14
- **Required**: false
### AlternateEmailAddress


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 15
- **Required**: false
### HumanResourcesSystemID


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 16
- **Required**: false
### CellPhone


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 17
- **Required**: false
### Title


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 18
- **Required**: false
### Gender


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 19
- **Required**: false
### EducationLevelCode


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 20
- **Required**: false
### EthnicityCode


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 21
- **Required**: false
### RaceCode1


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 22
- **Required**: false
### RaceCode2


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 23
- **Required**: false
### RaceCode3


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 24
- **Required**: false
### RaceCode4


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 25
- **Required**: false
### RaceCode5


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 26
- **Required**: false
### PositionStatusCode


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 27
- **Required**: false
### TotalYearsOfEduService


- **Type**: Int16
- **DefaultValue**: -1
- **ParameterValue**: Int16
- **PipelineInput**: false
- **Position**: 28
- **Required**: false
### TotalYearsInThisDistrict


- **Type**: Int16
- **DefaultValue**: -1
- **ParameterValue**: Int16
- **PipelineInput**: false
- **Position**: 29
- **Required**: false
### PreviousLastName


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 30
- **Required**: false
### PreviousFirstName


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 31
- **Required**: false
### PreviousMiddleName


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 32
- **Required**: false
### NameSuffix


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 33
- **Required**: false
### Address


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 34
- **Required**: false
### AddressCity


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 35
- **Required**: false
### AddressState


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 36
- **Required**: false
### AddressZipCode


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 37
- **Required**: false
### AddressZipExt


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 38
- **Required**: false
### HomePhone


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 39
- **Required**: false
### EmergencyContactName


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 40
- **Required**: false
### EmergencyContactPhone


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 41
- **Required**: false
## Examples 


###  Example 1 
```PowerShell
Edit-AeriesStaff -StaffID 1 -FirstName "Aeries" -LastName "Software"
```

This will edit a Staff in Aeries











## [Edit-AeriesStaffAssignment]
## Synopsis
Edit a Staff Assignment in Aeries 

## Syntax
```PowerShell
Edit-AeriesStaffAssignment [-StaffID] <Int32> [-AssignmentType] <String> [-Sequence] <Int16> [[-JobClassification] <String>] [[-FullTimePercentage] <Double>] 
[[-NonClassroomBasedJobAssignment1] <String>] [[-NonClassroomBasedJobAssignment2] <String>] [[-NonClassroomBasedJobAssignment3] <String>] 
[[-NonClassroomBasedJobAssignment4] <String>] [[-NonClassroomBasedJobAssignment5] <String>] [[-NonClassroomBasedJobAssignment6] <String>] 
[[-NonClassroomBasedJobAssignment7] <String>] [[-SchoolCode] <Int16>] [[-StartDate] <DateTime>] [[-EndDate] <DateTime>] [<CommonParameters>]
```
## Description
The Edit-AeriesStaffAssignment cmdlet is used to edit a Staff Assignment in Aeries
If the AssignmentType is classified, a max of 3 characters is allowed for JobClassification
If the AssignmentType is certificated, a max of 2 characters is allowed for JobClassification

## Parameters
### StaffID


- **Type**: Int32
- **DefaultValue**: 0
- **ParameterValue**: Int32
- **PipelineInput**: false
- **Position**: 1
- **Required**: true
### AssignmentType


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 2
- **Required**: true
### Sequence


- **Type**: Int16
- **DefaultValue**: 0
- **ParameterValue**: Int16
- **PipelineInput**: false
- **Position**: 3
- **Required**: true
### JobClassification

If the passed in value is blank or null, accept it 
Classified can have up to 3 character codes 
Certificated can have up to 2 character codes





- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 4
- **Required**: false
### FullTimePercentage


- **Type**: Double
- **DefaultValue**: -1
- **ParameterValue**: Double
- **PipelineInput**: false
- **Position**: 5
- **Required**: false
### NonClassroomBasedJobAssignment1


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 6
- **Required**: false
### NonClassroomBasedJobAssignment2


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 7
- **Required**: false
### NonClassroomBasedJobAssignment3


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 8
- **Required**: false
### NonClassroomBasedJobAssignment4


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 9
- **Required**: false
### NonClassroomBasedJobAssignment5


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 10
- **Required**: false
### NonClassroomBasedJobAssignment6


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 11
- **Required**: false
### NonClassroomBasedJobAssignment7


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 12
- **Required**: false
### SchoolCode


- **Type**: Int16
- **DefaultValue**: -1
- **ParameterValue**: Int16
- **PipelineInput**: false
- **Position**: 13
- **Required**: false
### StartDate


- **Type**: DateTime
- **ParameterValue**: DateTime
- **PipelineInput**: false
- **Position**: 14
- **Required**: false
### EndDate


- **Type**: DateTime
- **ParameterValue**: DateTime
- **PipelineInput**: false
- **Position**: 15
- **Required**: false
## Examples 


###  Example 1 
```PowerShell
Edit-AeriesStaffAssignment -StaffID 1 -AssignmentType "classified" -Sequence 1
```

This will edit a Staff Assignment for Staff ID 1 with an Assignment Type of "classified" and Sequence of 1 in Aeries











## [Edit-AeriesStudent]
## Synopsis
Edit a Student in Aeries 

## Syntax
```PowerShell
Edit-AeriesStudent [-StudentID] <Int32> [[-LastName] <String>] [[-FirstName] <String>] [[-MiddleName] <String>] [[-NameSuffix] <String>] [[-Gender] <String>] [[-Grade] 
<String>] [[-NextGrade] <String>] [[-NextSchool] <Int16>] [[-BirthDate] <DateTime>] [[-InactiveStatusCode] <String>] [[-HomePhone] <String>] [[-HomeLanguageCode] 
<String>] [[-CorrespondanceLanguageCode] <String>] [[-LanguageFluencyCode] <String>] [[-EthnicityCode] <String>] [[-Race1Code] <String>] [[-Race2Code] <String>] 
[[-Race3Code] <String>] [[-Race4Code] <String>] [[-Race5Code] <String>] [[-LastSchool] <Int16>] [[-ResidenceSchool] <Int16>] [[-NextResidenceSchool] <Int16>] 
[[-SchoolEnterDate] <DateTime>] [[-DistrictEnterDate] <DateTime>] [[-BirthCity] <String>] [[-BirthStateCode] <String>] [[-BirthCountryCode] <String>] 
[[-ParentEdLevelCode] <String>] [[-ParentGuardianName] <String>] [[-MailingAddress] <String>] [[-MailingAddressCity] <String>] [[-MailingAddressState] <String>] 
[[-MailingAddressZipCode] <String>] [[-MailingAddressZipExt] <String>] [[-ResidenceAddress] <String>] [[-ResidenceAddressCity] <String>] [[-ResidenceAddressState] 
<String>] [[-ResidenceAddressZipCode] <String>] [[-ResidenceAddressZipExt] <String>] [[-HomeLanguageSurveyFirstLanguageCode] <String>] 
[[-HomeLanguageSurveyPrimaryLanguageCode] <String>] [[-HomeLanguageSurveyHomeLanguageCode] <String>] [[-HomeLanguageSurveyAdultLanguageCode] <String>] [[-USEnterDate] 
<DateTime>] [[-USSchoolEnterDate] <DateTime>] [[-UserCode1] <String>] [[-UserCode2] <String>] [[-UserCode3] <String>] [[-UserCode4] <String>] [[-UserCode5] <String>] 
[[-UserCode6] <String>] [[-UserCode7] <String>] [[-UserCode8] <String>] [[-UserCode9] <String>] [[-UserCode10] <String>] [[-UserCode11] <String>] [[-UserCode12] 
<String>] [[-UserCode13] <String>] [[-WellbeingDate] <DateTime>] [[-WellbeingScore] <String>] [[-WellbeingAttentionCode] <String>] [<CommonParameters>]
```
## Description
The Edit-AeriesStudent cmdlet is used to edit a Student in Aeries
No fields are technically required other than StudentID, but you can update as many as you'd like in one call

## Parameters
### StudentID


- **Type**: Int32
- **DefaultValue**: 0
- **ParameterValue**: Int32
- **PipelineInput**: false
- **Position**: 1
- **Required**: true
### LastName


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 2
- **Required**: false
### FirstName


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 3
- **Required**: false
### MiddleName


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 4
- **Required**: false
### NameSuffix


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 5
- **Required**: false
### Gender


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 6
- **Required**: false
### Grade


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 7
- **Required**: false
### NextGrade


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 8
- **Required**: false
### NextSchool


- **Type**: Int16
- **DefaultValue**: -1
- **ParameterValue**: Int16
- **PipelineInput**: false
- **Position**: 9
- **Required**: false
### BirthDate


- **Type**: DateTime
- **ParameterValue**: DateTime
- **PipelineInput**: false
- **Position**: 10
- **Required**: false
### InactiveStatusCode


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 11
- **Required**: false
### HomePhone


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 12
- **Required**: false
### HomeLanguageCode


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 13
- **Required**: false
### CorrespondanceLanguageCode


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 14
- **Required**: false
### LanguageFluencyCode


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 15
- **Required**: false
### EthnicityCode


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 16
- **Required**: false
### Race1Code


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 17
- **Required**: false
### Race2Code


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 18
- **Required**: false
### Race3Code


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 19
- **Required**: false
### Race4Code


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 20
- **Required**: false
### Race5Code


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 21
- **Required**: false
### LastSchool


- **Type**: Int16
- **DefaultValue**: -1
- **ParameterValue**: Int16
- **PipelineInput**: false
- **Position**: 22
- **Required**: false
### ResidenceSchool


- **Type**: Int16
- **DefaultValue**: -1
- **ParameterValue**: Int16
- **PipelineInput**: false
- **Position**: 23
- **Required**: false
### NextResidenceSchool


- **Type**: Int16
- **DefaultValue**: -1
- **ParameterValue**: Int16
- **PipelineInput**: false
- **Position**: 24
- **Required**: false
### SchoolEnterDate


- **Type**: DateTime
- **ParameterValue**: DateTime
- **PipelineInput**: false
- **Position**: 25
- **Required**: false
### DistrictEnterDate


- **Type**: DateTime
- **ParameterValue**: DateTime
- **PipelineInput**: false
- **Position**: 26
- **Required**: false
### BirthCity


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 27
- **Required**: false
### BirthStateCode


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 28
- **Required**: false
### BirthCountryCode


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 29
- **Required**: false
### ParentEdLevelCode


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 30
- **Required**: false
### ParentGuardianName


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 31
- **Required**: false
### MailingAddress


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 32
- **Required**: false
### MailingAddressCity


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 33
- **Required**: false
### MailingAddressState


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 34
- **Required**: false
### MailingAddressZipCode


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 35
- **Required**: false
### MailingAddressZipExt


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 36
- **Required**: false
### ResidenceAddress


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 37
- **Required**: false
### ResidenceAddressCity


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 38
- **Required**: false
### ResidenceAddressState


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 39
- **Required**: false
### ResidenceAddressZipCode


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 40
- **Required**: false
### ResidenceAddressZipExt


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 41
- **Required**: false
### HomeLanguageSurveyFirstLanguageCode


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 42
- **Required**: false
### HomeLanguageSurveyPrimaryLanguageCode


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 43
- **Required**: false
### HomeLanguageSurveyHomeLanguageCode


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 44
- **Required**: false
### HomeLanguageSurveyAdultLanguageCode


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 45
- **Required**: false
### USEnterDate


- **Type**: DateTime
- **ParameterValue**: DateTime
- **PipelineInput**: false
- **Position**: 46
- **Required**: false
### USSchoolEnterDate


- **Type**: DateTime
- **ParameterValue**: DateTime
- **PipelineInput**: false
- **Position**: 47
- **Required**: false
### UserCode1


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 48
- **Required**: false
### UserCode2


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 49
- **Required**: false
### UserCode3


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 50
- **Required**: false
### UserCode4


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 51
- **Required**: false
### UserCode5


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 52
- **Required**: false
### UserCode6


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 53
- **Required**: false
### UserCode7


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 54
- **Required**: false
### UserCode8


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 55
- **Required**: false
### UserCode9


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 56
- **Required**: false
### UserCode10


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 57
- **Required**: false
### UserCode11


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 58
- **Required**: false
### UserCode12


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 59
- **Required**: false
### UserCode13


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 60
- **Required**: false
### WellbeingDate


- **Type**: DateTime
- **ParameterValue**: DateTime
- **PipelineInput**: false
- **Position**: 61
- **Required**: false
### WellbeingScore


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 62
- **Required**: false
### WellbeingAttentionCode


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 63
- **Required**: false
## Examples 


###  Example 1 
```PowerShell
Edit-AeriesStudent -StudentID 99400001 -FirstName "Aeries" -LastName "Software"
```

This will update Student ID 99400001 to have the First Name of "Aeries" and the Last Name of "Software"











## [Edit-AeriesStudentTest]
## Synopsis
Update Test Score in Aeries 

## Syntax
```PowerShell
Edit-AeriesStudentTest [-StudentID] <Int32> [-TestID] <String> [-TestPart] <Int16> [[-TestingAdministration] <String>] [-TestDate] <DateTime> [[-RawScore] <Int16>] 
[[-PercentCorrect] <Decimal>] [[-PerformanceLevel] <Int32>] [[-TestTypeCode] <String>] [[-TestSourceCode] <String>] [[-ScaleScore] <Int16>] [[-Other] <Int16>] 
[[-GradeEquivalency] <Int16>] [[-Percentile] <Int16>] [[-Stanine] <Int16>] [[-CurveEquivalent] <Int16>] [[-Rubric] <Int16>] [<CommonParameters>]
```
## Description
The Edit-AeriesStudentTest cmdlet is used to update Tests for a specific Student in Aeries

## Parameters
### StudentID


- **Type**: Int32
- **DefaultValue**: 0
- **ParameterValue**: Int32
- **PipelineInput**: false
- **Position**: 1
- **Required**: true
### TestID


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 2
- **Required**: true
### TestPart


- **Type**: Int16
- **DefaultValue**: 0
- **ParameterValue**: Int16
- **PipelineInput**: false
- **Position**: 3
- **Required**: true
### TestingAdministration


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 4
- **Required**: false
### TestDate


- **Type**: DateTime
- **ParameterValue**: DateTime
- **PipelineInput**: false
- **Position**: 5
- **Required**: true
### RawScore


- **Type**: Int16
- **DefaultValue**: -1
- **ParameterValue**: Int16
- **PipelineInput**: false
- **Position**: 6
- **Required**: false
### PercentCorrect


- **Type**: Decimal
- **DefaultValue**: -1
- **ParameterValue**: Decimal
- **PipelineInput**: false
- **Position**: 7
- **Required**: false
### PerformanceLevel


- **Type**: Int32
- **DefaultValue**: -1
- **ParameterValue**: Int32
- **PipelineInput**: false
- **Position**: 8
- **Required**: false
### TestTypeCode


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 9
- **Required**: false
### TestSourceCode


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 10
- **Required**: false
### ScaleScore


- **Type**: Int16
- **DefaultValue**: -1
- **ParameterValue**: Int16
- **PipelineInput**: false
- **Position**: 11
- **Required**: false
### Other


- **Type**: Int16
- **DefaultValue**: -1
- **ParameterValue**: Int16
- **PipelineInput**: false
- **Position**: 12
- **Required**: false
### GradeEquivalency


- **Type**: Int16
- **DefaultValue**: -1
- **ParameterValue**: Int16
- **PipelineInput**: false
- **Position**: 13
- **Required**: false
### Percentile


- **Type**: Int16
- **DefaultValue**: -1
- **ParameterValue**: Int16
- **PipelineInput**: false
- **Position**: 14
- **Required**: false
### Stanine


- **Type**: Int16
- **DefaultValue**: -1
- **ParameterValue**: Int16
- **PipelineInput**: false
- **Position**: 15
- **Required**: false
### CurveEquivalent


- **Type**: Int16
- **DefaultValue**: -1
- **ParameterValue**: Int16
- **PipelineInput**: false
- **Position**: 16
- **Required**: false
### Rubric


- **Type**: Int16
- **DefaultValue**: -1
- **ParameterValue**: Int16
- **PipelineInput**: false
- **Position**: 17
- **Required**: false
## Examples 


###  Example 1 
```PowerShell
Edit-AeriesStudentTest -StudentID 99400001 -TestID "ELPAC" -TestPart 0 -TestingAdministration "0322" -TestDate "2022-03-12" -Other 5
```

This will edit the Test for the specific Student ID in Aeries with the given TestID, TestPart, TestingAdministration and TestDate











## [Get-AeriesAbsenceCode]
## Synopsis
Get one or all Absence Codes from Aeries for a specific School 

## Syntax
```PowerShell
Get-AeriesAbsenceCode [-SchoolCode] <Int16> [[-AbsenceCode] <String>] [<CommonParameters>]
```
## Description
The Get-AeriesAbsenceCode cmdlet is used to retrieve one or all Absence Codes for a specific School from Aeries

## Parameters
### SchoolCode


- **Type**: Int16
- **DefaultValue**: 0
- **ParameterValue**: Int16
- **PipelineInput**: false
- **Position**: 1
- **Required**: true
### AbsenceCode

Specific Absence Code to pull





- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 2
- **Required**: false
## Examples 


###  Example 1 
```PowerShell
Get-AeriesAbsenceCode -SchoolCode 994
```

This will return all Absence Codes for School 994 from Aeries












###  Example 2 
```PowerShell
Get-AeriesAbsenceCode -SchoolCode 994 -AbsenceCode "A"
```

This will return the Absence Code "A" for School 994 from Aeries











## [Get-AeriesActivity]
## Synopsis
Get Activities and Awards from Aeries 

## Syntax
```PowerShell
Get-AeriesActivity [-SchoolCode] <Int16> [[-StudentID] <Int32>] [[-Code] <String>] [[-Sequence] <Int16>] [<CommonParameters>]
```
## Description
The Get-AeriesActivity cmdlet is used to retrieve Activities and Awards for all or a specific Student from Aeries

## Parameters
### SchoolCode


- **Type**: Int16
- **DefaultValue**: 0
- **ParameterValue**: Int16
- **PipelineInput**: false
- **Position**: 1
- **Required**: true
### StudentID


- **Type**: Int32
- **DefaultValue**: 0
- **ParameterValue**: Int32
- **PipelineInput**: false
- **Position**: 2
- **Required**: false
### Code

Used to get Activity with a specific code





- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 3
- **Required**: false
### Sequence

Used to get a specific Activity





- **Type**: Int16
- **DefaultValue**: 0
- **ParameterValue**: Int16
- **PipelineInput**: false
- **Position**: 4
- **Required**: false
## Examples 


###  Example 1 
```PowerShell
Get-AeriesActivity -SchoolCode 994
```

This will return all Activities and Awards for all Students at the given School Code from Aeries












###  Example 2 
```PowerShell
Get-AeriesActivity -SchoolCode 994 -Code "600"
```

This will return all Activities and Awards for all Students at the given School Code from Aeries












###  Example 3 
```PowerShell
Get-AeriesActivity -SchoolCode 994 -StudentID 99400001
```

This will return all Activities and Awards for the given Student ID at the given School Code from Aeries












###  Example 4 
```PowerShell
Get-AeriesActivity -SchoolCode 994 -StudentID 99400001 -Code "600"
```

This will return all Activities and Awards for the given Student ID at the given School Code from Aeries












###  Example 5 
```PowerShell
Get-AeriesActivity -SchoolCode 994 -StudentID 99400001 -Sequence 7
```

This will return an Activity or Award for the given Sequence Number, Student ID and School Code from Aeries











## [Get-AeriesAlternateCourseRequest]
## Synopsis
Get Alternate Course Requests from Aeries 

## Syntax
```PowerShell
Get-AeriesAlternateCourseRequest [-SchoolCode] <Int16> [[-StudentID] <Int32>] [[-Sequence] <Int16>] [[-StudentNumber] <Int32>] [<CommonParameters>]
```
## Description
The Get-AeriesAlternateCourseRequest cmdlet is used to retrieve a filtered set or all Alternate Course Requests from Aeries

## Parameters
### SchoolCode


- **Type**: Int16
- **DefaultValue**: 0
- **ParameterValue**: Int16
- **PipelineInput**: false
- **Position**: 1
- **Required**: true
### StudentID


- **Type**: Int32
- **DefaultValue**: 0
- **ParameterValue**: Int32
- **PipelineInput**: false
- **Position**: 2
- **Required**: false
### Sequence


- **Type**: Int16
- **DefaultValue**: 0
- **ParameterValue**: Int16
- **PipelineInput**: false
- **Position**: 3
- **Required**: false
### StudentNumber


- **Type**: Int32
- **DefaultValue**: 0
- **ParameterValue**: Int32
- **PipelineInput**: false
- **Position**: 4
- **Required**: false
## Examples 


###  Example 1 
```PowerShell
Get-AeriesAlternateCourseRequest -SchoolCode 994
```

This will return all Alternate Course Requests for School Code 994 from Aeries












###  Example 2 
```PowerShell
Get-AeriesAlternateCourseRequest -SchoolCode 994 -StudentID 99400002
```

This will return the Alternate Course Requests for Student ID 99400002 from School Code 994 from Aeries












###  Example 3 
```PowerShell
Get-AeriesAlternateCourseRequest -SchoolCode 994 -StudentID 99400002 -Sequence 2
```

This will return the Alternate Course Request Sequence 2 for Student ID 99400002 from School Code 994 from Aeries












###  Example 4 
```PowerShell
Get-AeriesAlternateCourseRequest -SchoolCode 994 -StudentNumber 2
```

This will return the Alternate Course Requests for Student Number 2 from School Code 994 from Aeries












###  Example 5 
```PowerShell
Get-AeriesAlternateCourseRequest -SchoolCode 994 -StudentNumber 2 -Sequence 2
```

This will return the Alternate Course Request Sequence 2 for Student Number 2 from School Code 994 from Aeries











## [Get-AeriesAssertiveDiscipline]
## Synopsis
Get Assertive Discipline from Aeries 

## Syntax
```PowerShell
Get-AeriesAssertiveDiscipline [-SchoolCode] <Int16> [[-StudentID] <Int32>] [<CommonParameters>]
```
## Description
The Get-AeriesAssertiveDiscipline cmdlet is used to retrieve Assertive Discipline for all or a specific Student from Aeries

## Parameters
### SchoolCode


- **Type**: Int16
- **DefaultValue**: 0
- **ParameterValue**: Int16
- **PipelineInput**: false
- **Position**: 1
- **Required**: true
### StudentID


- **Type**: Int32
- **DefaultValue**: 0
- **ParameterValue**: Int32
- **PipelineInput**: false
- **Position**: 2
- **Required**: false
## Examples 


###  Example 1 
```PowerShell
Get-AeriesAssertiveDiscipline -SchoolCode 994
```

This will return all Assertive Disciplines for all Students at the specified School Code from Aeries












###  Example 2 
```PowerShell
Get-AeriesAssertiveDiscipline -SchoolCode 994 -StudentID 99400001
```

This will return all Assertive Disciplines for the specific Student ID at the specified School Code from Aeries











## [Get-AeriesAttendanceHistoryCodes]
## Synopsis
Get Attendace History Codes from Aeries 

## Syntax
```PowerShell
Get-AeriesAttendanceHistoryCodes [-SchoolCode] <Int16> [[-StartYear] <Int32>] [<CommonParameters>]
```
## Description
The Get-AeriesAttendanceHistoryCodes cmdlet is used to retrieve all of Attendace History Codes from Aeries

## Parameters
### SchoolCode


- **Type**: Int16
- **DefaultValue**: 0
- **ParameterValue**: Int16
- **PipelineInput**: false
- **Position**: 1
- **Required**: true
### StartYear

Start Year (Will format to be Academic Year of YYYY-YYYY)





- **Type**: Int32
- **DefaultValue**: 0
- **ParameterValue**: Int32
- **PipelineInput**: false
- **Position**: 2
- **Required**: false
## Examples 


###  Example 1 
```PowerShell
Get-AeriesAttendanceHistoryCodes -SchoolCode 994
```

This will return all Attendace History Codes from Aeries for School Code 994












###  Example 2 
```PowerShell
Get-AeriesAttendanceHistoryCodes -SchoolCode 994 -StartYear 2020
```

This will return all Attendace History Codes from Aeries for Academic Year 2020-2021 at School Code 994











## [Get-AeriesAttendanceHistoryDetail]
## Synopsis
Get Attendace History Detail from Aeries 

## Syntax
```PowerShell
Get-AeriesAttendanceHistoryDetail [-SchoolCode] <Int16> [[-StudentID] <Int32>] [[-StartYear] <Int32>] [<CommonParameters>]
```
## Description
The Get-AeriesAttendanceHistoryDetail cmdlet is used to retrieve a specific or all of Student Attendace History Details from Aeries

## Parameters
### SchoolCode


- **Type**: Int16
- **DefaultValue**: 0
- **ParameterValue**: Int16
- **PipelineInput**: false
- **Position**: 1
- **Required**: true
### StudentID


- **Type**: Int32
- **DefaultValue**: 0
- **ParameterValue**: Int32
- **PipelineInput**: false
- **Position**: 2
- **Required**: false
### StartYear

Start Year (Will format to be Academic Year of YYYY-YYYY)





- **Type**: Int32
- **DefaultValue**: 0
- **ParameterValue**: Int32
- **PipelineInput**: false
- **Position**: 3
- **Required**: false
## Examples 


###  Example 1 
```PowerShell
Get-AeriesAttendanceHistoryDetail -SchoolCode 994
```

This will return all Attendace History Details from Aeries for School Code 994












###  Example 2 
```PowerShell
Get-AeriesAttendanceHistoryDetail -SchoolCode 994 -StudentID 99400001
```

This will return all Attendace History Details from Aeries for Student ID 99400001












###  Example 3 
```PowerShell
Get-AeriesAttendanceHistoryDetail -SchoolCode 994 -StartYear 2020
```

This will return all Attendace History Details from Aeries for Academic Year 2020-2021 at School Code 994











## [Get-AeriesAttendanceHistorySummary]
## Synopsis
Get Attendace History Summary from Aeries 

## Syntax
```PowerShell
Get-AeriesAttendanceHistorySummary [-SchoolCode] <Int16> [[-StudentID] <Int32>] [[-StartYear] <Int32>] [<CommonParameters>]
```
## Description
The Get-AeriesAttendanceHistorySummary cmdlet is used to retrieve a specific or all of Student Attendance History Summaries from Aeries

## Parameters
### SchoolCode


- **Type**: Int16
- **DefaultValue**: 0
- **ParameterValue**: Int16
- **PipelineInput**: false
- **Position**: 1
- **Required**: true
### StudentID


- **Type**: Int32
- **DefaultValue**: 0
- **ParameterValue**: Int32
- **PipelineInput**: false
- **Position**: 2
- **Required**: false
### StartYear

Start Year (Will format to be Academic Year of YYYY-YYYY)





- **Type**: Int32
- **DefaultValue**: 0
- **ParameterValue**: Int32
- **PipelineInput**: false
- **Position**: 3
- **Required**: false
## Examples 


###  Example 1 
```PowerShell
Get-AeriesAttendanceHistorySummary -SchoolCode 994
```

This will return all Attendace History Summaries from Aeries for School Code 994












###  Example 2 
```PowerShell
Get-AeriesAttendanceHistorySummary -SchoolCode 994 -StudentID 99400001
```

This will return all Attendance History Summaries from Aeries for Student ID 99400001












###  Example 3 
```PowerShell
Get-AeriesAttendanceHistorySummary -SchoolCode 994 -StartYear 2020
```

This will return all Attendance History Summaries from Aeries for Academic Year 2020-2021 at School Code 994











## [Get-AeriesAuthorization]
## Synopsis
Get Authorizations from Aeries 

## Syntax
```PowerShell
Get-AeriesAuthorization [-SchoolCode] <Int16> [[-StudentID] <Int32>] [[-Sequence] <Int16>] [<CommonParameters>]
```
## Description
The Get-AeriesAuthorization cmdlet is used to retrieve Authorizations for all or a specific Student from Aeries

## Parameters
### SchoolCode


- **Type**: Int16
- **DefaultValue**: 0
- **ParameterValue**: Int16
- **PipelineInput**: false
- **Position**: 1
- **Required**: true
### StudentID


- **Type**: Int32
- **DefaultValue**: 0
- **ParameterValue**: Int32
- **PipelineInput**: false
- **Position**: 2
- **Required**: false
### Sequence


- **Type**: Int16
- **DefaultValue**: 0
- **ParameterValue**: Int16
- **PipelineInput**: false
- **Position**: 3
- **Required**: false
## Examples 


###  Example 1 
```PowerShell
Get-AeriesAuthorization -SchoolCode 994
```

This will return all Authorizations for all Students at the given School Code from Aeries












###  Example 2 
```PowerShell
Get-AeriesAuthorization -SchoolCode 994 -StudentID 99400001
```

This will return all Authorizations for the given Student ID at the given School Code from Aeries












###  Example 3 
```PowerShell
Get-AeriesAuthorization -SchoolCode 994 -StudentID 99400001 -Sequence 5
```

This will return specific Authorization for the given Student ID at the given School Code from Aeries











## [Get-AeriesBellSchedule]
## Synopsis
Get Bell Schedules from Aeries for a specific School 

## Syntax
```PowerShell
Get-AeriesBellSchedule [-SchoolCode] <Int16> [[-Date] <DateTime>] [<CommonParameters>]
```
## Description
The Get-AeriesBellSchedule cmdlet is used to retrieve Bell Schedules from a specific School from Aeries

## Parameters
### SchoolCode


- **Type**: Int16
- **DefaultValue**: 0
- **ParameterValue**: Int16
- **PipelineInput**: false
- **Position**: 1
- **Required**: true
### Date

Specific date to pull Bell Schedule for





- **Type**: DateTime
- **ParameterValue**: DateTime
- **PipelineInput**: false
- **Position**: 2
- **Required**: false
## Examples 


###  Example 1 
```PowerShell
Get-AeriesBellSchedule -SchoolCode 994
```

This will return Bell Schedules for School 994 from Aeries












###  Example 2 
```PowerShell
Get-AeriesBellSchedule -SchoolCode 994 -Date (Get-Date "2021-04-08")
```

This will return Bell Schedules for School 994 from Aeries on the specified Date











## [Get-AeriesClassCalendar]
## Synopsis
Get Class Calendars from Aeries 

## Syntax
```PowerShell
Get-AeriesClassCalendar [-SchoolCode] <Int16> [[-Sequence] <Int16>] [-GetDates] [[-StartYear] <Int32>] [<CommonParameters>]
```
## Description
The Get-AeriesClassCalendar cmdlet is used to retrieve a filtered set or all Class Calendars from Aeries

## Parameters
### SchoolCode


- **Type**: Int16
- **DefaultValue**: 0
- **ParameterValue**: Int16
- **PipelineInput**: false
- **Position**: 1
- **Required**: true
### Sequence


- **Type**: Int16
- **DefaultValue**: 0
- **ParameterValue**: Int16
- **PipelineInput**: false
- **Position**: 2
- **Required**: false
### GetDates

Switch for pulling Dates for a Class Calendar





- **Type**: SwitchParameter
- **DefaultValue**: False
- **ParameterValue**: SwitchParameter
- **PipelineInput**: false
- **Position**: named
- **Required**: false
### StartYear

Start Year (Will format to be Academic Year of YYYY-YYYY)





- **Type**: Int32
- **DefaultValue**: 0
- **ParameterValue**: Int32
- **PipelineInput**: false
- **Position**: 3
- **Required**: false
## Examples 


###  Example 1 
```PowerShell
Get-AeriesClassCalendar -SchoolCode 894
```

This will return all Class Calendars for School Code 894 from Aeries












###  Example 2 
```PowerShell
Get-AeriesClassCalendar -SchoolCode 894 -StartYear 2020
```

This will return all Class Calendars for School Code 894 that apply to Academic Year 2020-2021 from Aeries












###  Example 3 
```PowerShell
Get-AeriesClassCalendar -SchoolCode 894 -Sequence 14
```

This will return the Class Calendar with Sequence 14 from School Code 894 from Aeries












###  Example 4 
```PowerShell
Get-AeriesClassCalendar -SchoolCode 894 -Sequence 14 -GetDates
```

This will return the Dates for Class Calendar with Sequence 14 from School Code 894 from Aeries











## [Get-AeriesCodeSet]
## Synopsis
Get a Code Set from Aeries 

## Syntax
```PowerShell
Get-AeriesCodeSet [-Table] <String> [-Field] <String> [<CommonParameters>]
```
## Description
The Get-AeriesCodeSet cmdlet is used to retrieve the Code Set for a specific Table and Field from Aeries

## Parameters
### Table

Table Code





- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 1
- **Required**: true
### Field

Field Code





- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 2
- **Required**: true
## Examples 


###  Example 1 
```PowerShell
Get-AeriesCodeSet -Table "STU" -Field "TG"
```

This will return the Code Set from Aeries for STU.TG (Student Tag)











## [Get-AeriesContact]
## Synopsis
Get Contacts from Aeries 

## Syntax
```PowerShell
Get-AeriesContact [-SchoolCode] <Int16> [[-StudentID] <Int32>] [<CommonParameters>]
```
## Description
The Get-AeriesContact cmdlet is used to retrieve Contacts for all or a specific Student from Aeries

## Parameters
### SchoolCode


- **Type**: Int16
- **DefaultValue**: 0
- **ParameterValue**: Int16
- **PipelineInput**: false
- **Position**: 1
- **Required**: true
### StudentID


- **Type**: Int32
- **DefaultValue**: 0
- **ParameterValue**: Int32
- **PipelineInput**: false
- **Position**: 2
- **Required**: false
## Examples 


###  Example 1 
```PowerShell
Get-AeriesContact -SchoolCode 994
```

This will return all Contacts for all Students at the given School Code from Aeries












###  Example 2 
```PowerShell
Get-AeriesContact -SchoolCode 994 -StudentID 99400001
```

This will return all Contacts for the given Student ID at the given School Code from Aeries











## [Get-AeriesCourseDataChanges]
## Synopsis
Get Course Data Changes from Aeries 

## Syntax
```PowerShell
Get-AeriesCourseDataChanges [-DateTime] <DateTime> [<CommonParameters>]
```
## Description
The Get-AeriesCourseDataChanges cmdlet is used to retrieve all Course Data Changes from Aeries since a given date

## Parameters
### DateTime

Date Object to use for filters





- **Type**: DateTime
- **ParameterValue**: DateTime
- **PipelineInput**: false
- **Position**: 1
- **Required**: true
## Examples 


###  Example 1 
```PowerShell
Get-AeriesCourseDataChanges -DateTime (Get-Date "2021-04-09 9:00AM")
```

This will return the requested Course Data Changes from Aeries











## [Get-AeriesCourseInformation]
## Synopsis
Get Course Information from Aeries 

## Syntax
```PowerShell
Get-AeriesCourseInformation [[-CourseID] <String>] [<CommonParameters>]
```
## Description
The Get-AeriesCourseInformation cmdlet is used to retrieve a filtered set or all Course Information from Aeries

## Parameters
### CourseID


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 1
- **Required**: false
## Examples 


###  Example 1 
```PowerShell
Get-AeriesCourseInformation
```

This will return all Course Information for School Code 994 from Aeries












###  Example 2 
```PowerShell
Get-AeriesCourseInformation -CourseID "100"
```

This will return the Course Information for Student ID 99400001 from School Code 994 from Aeries











## [Get-AeriesCourseRequest]
## Synopsis
Get Course Requests from Aeries 

## Syntax
```PowerShell
Get-AeriesCourseRequest [-SchoolCode] <Int16> [[-StudentID] <Int32>] [[-Sequence] <Int16>] [[-StudentNumber] <Int32>] [<CommonParameters>]
```
## Description
The Get-AeriesCourseRequest cmdlet is used to retrieve a filtered set or all Course Requests from Aeries

## Parameters
### SchoolCode


- **Type**: Int16
- **DefaultValue**: 0
- **ParameterValue**: Int16
- **PipelineInput**: false
- **Position**: 1
- **Required**: true
### StudentID


- **Type**: Int32
- **DefaultValue**: 0
- **ParameterValue**: Int32
- **PipelineInput**: false
- **Position**: 2
- **Required**: false
### Sequence


- **Type**: Int16
- **DefaultValue**: 0
- **ParameterValue**: Int16
- **PipelineInput**: false
- **Position**: 3
- **Required**: false
### StudentNumber


- **Type**: Int32
- **DefaultValue**: 0
- **ParameterValue**: Int32
- **PipelineInput**: false
- **Position**: 4
- **Required**: false
## Examples 


###  Example 1 
```PowerShell
Get-AeriesCourseRequest -SchoolCode 994
```

This will return all Course Requests for School Code 994 from Aeries












###  Example 2 
```PowerShell
Get-AeriesCourseRequest -SchoolCode 994 -StudentID 99400002
```

This will return the Course Requests for Student ID 99400002 from School Code 994 from Aeries












###  Example 3 
```PowerShell
Get-AeriesCourseRequest -SchoolCode 994 -StudentID 99400002 -Sequence 5
```

This will return the Course Request Sequence 5 for Student ID 99400002 from School Code 994 from Aeries












###  Example 4 
```PowerShell
Get-AeriesCourseRequest -SchoolCode 994 -StudentNumber 2
```

This will return the Course Requests for Student Number 2 from School Code 994 from Aeries












###  Example 5 
```PowerShell
Get-AeriesCourseRequest -SchoolCode 994 -StudentNumber 2 -Sequence 5
```

This will return the Course Request Sequence 5 for Student Number 2 from School Code 994 from Aeries











## [Get-AeriesDistrictSupplemental]
## Synopsis
Get District Supplemental from Aeries 

## Syntax
```PowerShell
Get-AeriesDistrictSupplemental [-SchoolCode] <Int16> [[-StudentID] <Int32>] [<CommonParameters>]
```
## Description
The Get-AeriesDistrictSupplemental cmdlet is used to retrieve District Supplemental for all or a specific Student from Aeries

## Parameters
### SchoolCode


- **Type**: Int16
- **DefaultValue**: 0
- **ParameterValue**: Int16
- **PipelineInput**: false
- **Position**: 1
- **Required**: true
### StudentID


- **Type**: Int32
- **DefaultValue**: 0
- **ParameterValue**: Int32
- **PipelineInput**: false
- **Position**: 2
- **Required**: false
## Examples 


###  Example 1 
```PowerShell
Get-AeriesDistrictSupplemental -SchoolCode 994
```

This will return all District Supplemental for all Students at the specified School Code from Aeries












###  Example 2 
```PowerShell
Get-AeriesDistrictSupplemental -SchoolCode 994 -StudentID 99400001
```

This will return all District Supplemental for the specific Student ID at the specified School Code from Aeries











## [Get-AeriesFee]
## Synopsis
Get Fees and Fines from Aeries 

## Syntax
```PowerShell
Get-AeriesFee [-SchoolCode] <Int16> [[-StudentID] <Int32>] [<CommonParameters>]
```
## Description
The Get-AeriesFee cmdlet is used to retrieve Fees and Fines for all or a specific Student from Aeries

## Parameters
### SchoolCode


- **Type**: Int16
- **DefaultValue**: 0
- **ParameterValue**: Int16
- **PipelineInput**: false
- **Position**: 1
- **Required**: true
### StudentID


- **Type**: Int32
- **DefaultValue**: 0
- **ParameterValue**: Int32
- **PipelineInput**: false
- **Position**: 2
- **Required**: false
## Examples 


###  Example 1 
```PowerShell
Get-AeriesFee -SchoolCode 994
```

This will return all Fees and Fines for all Students at the specified School Code from Aeries












###  Example 2 
```PowerShell
Get-AeriesFee -SchoolCode 994 -StudentID 99400001
```

This will return all Fees and Fines for the specific Student ID at the specified School Code from Aeries











## [Get-AeriesFlexPeriod]
## Synopsis
Get Flex Periods from Aeries 

## Syntax
```PowerShell
Get-AeriesFlexPeriod [-SchoolCode] <Int16> [[-Sequence] <Int16>] [[-StartYear] <Int32>] [<CommonParameters>]
```
## Description
The Get-AeriesFlexPeriod cmdlet is used to retrieve a filtered set or all Flex Periods from Aeries

## Parameters
### SchoolCode


- **Type**: Int16
- **DefaultValue**: 0
- **ParameterValue**: Int16
- **PipelineInput**: false
- **Position**: 1
- **Required**: true
### Sequence


- **Type**: Int16
- **DefaultValue**: 0
- **ParameterValue**: Int16
- **PipelineInput**: false
- **Position**: 2
- **Required**: false
### StartYear

Start Year (Will format to be Academic Year of YYYY-YYYY)





- **Type**: Int32
- **DefaultValue**: 0
- **ParameterValue**: Int32
- **PipelineInput**: false
- **Position**: 3
- **Required**: false
## Examples 


###  Example 1 
```PowerShell
Get-AeriesFlexPeriod -SchoolCode 894
```

This will return all Flex Periods for School Code 894 from Aeries












###  Example 2 
```PowerShell
Get-AeriesFlexPeriod -SchoolCode 894 -StartYear 2020
```

This will return all Flex Periods for School Code 894 that apply to Academic Year 2020-2021 from Aeries












###  Example 3 
```PowerShell
Get-AeriesFlexPeriod -SchoolCode 894 -Sequence 2
```

This will return the Flex Period with Sequence 2 from School Code 894 from Aeries











## [Get-AeriesGradebook]
## Synopsis
Get Gradebook from Aeries 

## Syntax
```PowerShell
Get-AeriesGradebook [[-GradebookNumber] <Int32>] [[-StaffID] <Int32>] [[-SchoolCode] <Int16>] [[-SectionNumber] <Int16>] [<CommonParameters>]
```
## Description
The Get-AeriesGradebook cmdlet is used to retrieve a specific or all Gradebooks from Aeries

## Parameters
### GradebookNumber


- **Type**: Int32
- **DefaultValue**: 0
- **ParameterValue**: Int32
- **PipelineInput**: false
- **Position**: 1
- **Required**: false
### StaffID


- **Type**: Int32
- **DefaultValue**: 0
- **ParameterValue**: Int32
- **PipelineInput**: false
- **Position**: 2
- **Required**: false
### SchoolCode


- **Type**: Int16
- **DefaultValue**: 0
- **ParameterValue**: Int16
- **PipelineInput**: false
- **Position**: 3
- **Required**: false
### SectionNumber


- **Type**: Int16
- **DefaultValue**: 0
- **ParameterValue**: Int16
- **PipelineInput**: false
- **Position**: 4
- **Required**: false
## Examples 


###  Example 1 
```PowerShell
Get-AeriesGradebook -GradebookNumber 4487750
```

This will return the Gradebook with Number 4487750 from Aeries












###  Example 2 
```PowerShell
Get-AeriesGradebook -StaffID 994605
```

This will return all Gradebooks associated to Staff ID 994605 from Aeries












###  Example 3 
```PowerShell
Get-AeriesGradebook -SchoolCode 994 -SectionNumber 43
```

This will return the Gradebooks associated to School Code 994 and Section Number 43 from Aeries











## [Get-AeriesGradebookAssignment]
## Synopsis
Get Gradebook Assignments from Aeries 

## Syntax
```PowerShell
Get-AeriesGradebookAssignment [[-GradebookNumber] <Int32>] [[-AssignmentNumber] <Int32>] [[-AssignmentUniqueID] <String>] [<CommonParameters>]
```
## Description
The Get-AeriesGradebookAssignment cmdlet is used to retrieve a specific or all Gradebook Assignments from Aeries

## Parameters
### GradebookNumber


- **Type**: Int32
- **DefaultValue**: 0
- **ParameterValue**: Int32
- **PipelineInput**: false
- **Position**: 1
- **Required**: false
### AssignmentNumber


- **Type**: Int32
- **DefaultValue**: 0
- **ParameterValue**: Int32
- **PipelineInput**: false
- **Position**: 2
- **Required**: false
### AssignmentUniqueID


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 3
- **Required**: false
## Examples 


###  Example 1 
```PowerShell
Get-AeriesGradebookAssignment -GradebookNumber 4487750
```

This will return the Gradebook Assignments for Gradebook Number 4487750 from Aeries












###  Example 2 
```PowerShell
Get-AeriesGradebookAssignment -GradebookNumber 4487750 -AssignmentNumber 1
```

This will return all Gradebooks associated to Staff ID 994605 from Aeries












###  Example 3 
```PowerShell
Get-AeriesGradebookAssignment -AssignmentUniqueID "059FE76C-05C1-40DD-8B95-1FFA961DE488"
```

This will return the Gradebooks associated to School Code 994 and Section Number 43 from Aeries











## [Get-AeriesGradebookAssignmentScore]
## Synopsis
Get Gradebook Assignment Scores from Aeries 

## Syntax
```PowerShell
Get-AeriesGradebookAssignmentScore [[-GradebookNumber] <Int32>] [[-AssignmentNumber] <Int32>] [[-AssignmentUniqueID] <String>] [[-StudentID] <Int32>] 
[<CommonParameters>]
```
## Description
The Get-AeriesGradebookAssignmentScore cmdlet is used to retrieve a specific or all Gradebook Assignment Scores from Aeries

## Parameters
### GradebookNumber


- **Type**: Int32
- **DefaultValue**: 0
- **ParameterValue**: Int32
- **PipelineInput**: false
- **Position**: 1
- **Required**: false
### AssignmentNumber


- **Type**: Int32
- **DefaultValue**: 0
- **ParameterValue**: Int32
- **PipelineInput**: false
- **Position**: 2
- **Required**: false
### AssignmentUniqueID


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 3
- **Required**: false
### StudentID


- **Type**: Int32
- **DefaultValue**: 0
- **ParameterValue**: Int32
- **PipelineInput**: false
- **Position**: 4
- **Required**: false
## Examples 


###  Example 1 
```PowerShell
Get-AeriesGradebookAssignmentScore -GradebookNumber 4487750 -AssignmentNumber 1
```

This will return the Gradebook Assignment Scores for Gradebook Number 4487750 and Assignment 1 from Aeries












###  Example 2 
```PowerShell
Get-AeriesGradebookAssignmentScore -GradebookNumber 4487750 -AssignmentNumber 1 -StudentID 99400015
```

This will return all Gradebook Assignemtn Scores for Student ID 99400015 on Assignment 1 in Gradebook Number 4487750 from Aeries












###  Example 3 
```PowerShell
Get-AeriesGradebookAssignmentScore -AssignmentUniqueID "059FE76C-05C1-40DD-8B95-1FFA961DE488"
```

This will return the Gradebook Assignment Scores for Gradebook Assignment "059FE76C-05C1-40DD-8B95-1FFA961DE488" from Aeries












###  Example 4 
```PowerShell
Get-AeriesGradebookAssignmentScore -AssignmentUniqueID "059FE76C-05C1-40DD-8B95-1FFA961DE488" -StudentID 99400015
```

This will return the Gradebook Assignment Scores for Gradebook Assignment "059FE76C-05C1-40DD-8B95-1FFA961DE488" and Student ID 99400015 from Aeries











## [Get-AeriesGradebookFinalMarks]
## Synopsis
Get Gradebook Final Marks from Aeries 

## Syntax
```PowerShell
Get-AeriesGradebookFinalMarks [-GradebookNumber] <Int32> [<CommonParameters>]
```
## Description
The Get-AeriesGradebookFinalMarks cmdlet is used to retrieve Final Marks for a Gradebook from Aeries

## Parameters
### GradebookNumber


- **Type**: Int32
- **DefaultValue**: 0
- **ParameterValue**: Int32
- **PipelineInput**: false
- **Position**: 1
- **Required**: true
## Examples 


###  Example 1 
```PowerShell
Get-AeriesGradebookFinalMarks -GradebookNumber 4487750
```

This will return the Final Marks for Gradebook Number 4487750 from Aeries











## [Get-AeriesGradebookStudent]
## Synopsis
Get Gradebook Students from Aeries 

## Syntax
```PowerShell
Get-AeriesGradebookStudent [-GradebookNumber] <Int32> [-Term] <String> [[-StudentID] <Int32>] [<CommonParameters>]
```
## Description
The Get-AeriesGradebookStudent cmdlet is used to retrieve a specific or all Gradebook Students from Aeries

## Parameters
### GradebookNumber


- **Type**: Int32
- **DefaultValue**: 0
- **ParameterValue**: Int32
- **PipelineInput**: false
- **Position**: 1
- **Required**: true
### Term


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 2
- **Required**: true
### StudentID


- **Type**: Int32
- **DefaultValue**: 0
- **ParameterValue**: Int32
- **PipelineInput**: false
- **Position**: 3
- **Required**: false
## Examples 


###  Example 1 
```PowerShell
Get-AeriesGradebookStudent -GradebookNumber 4487750 -Term "Y"
```

This will return the Gradebook Students for Gradebook Number 4487750 and Term "Y" from Aeries












###  Example 2 
```PowerShell
Get-AeriesGradebookStudent -GradebookNumber 4487750 -Term "Y" -StudentID 99400015
```

This will return the Gradebook Student for Gradebook Number 4487750, Term "Y" and Student ID 99400015 from Aeries











## [Get-AeriesGraduationRequirement]
## Synopsis
Get Graduation Requirements from Aeries 

## Syntax
```PowerShell
Get-AeriesGraduationRequirement [-SchoolCode] <Int16> [<CommonParameters>]
```
## Description
The Get-AeriesGraduationRequirement cmdlet is used to retrieve Graduation Requirements for a specific School from Aeries

## Parameters
### SchoolCode


- **Type**: Int16
- **DefaultValue**: 0
- **ParameterValue**: Int16
- **PipelineInput**: false
- **Position**: 1
- **Required**: true
## Examples 


###  Example 1 
```PowerShell
Get-AeriesGraduationRequirement -SchoolCode 994
```

This will return Graduation Requirements from Aeries at School 994











## [Get-AeriesReportCardMarkingPeriod]
## Synopsis
Get Report Card Marking Periods from Aeries 

## Syntax
```PowerShell
Get-AeriesReportCardMarkingPeriod [-SchoolCode] <Int16> [<CommonParameters>]
```
## Description
The Get-AeriesReportCardMarkingPeriod cmdlet is used to retrieve Repot Card Marking Periods for a specific School from Aeries

## Parameters
### SchoolCode


- **Type**: Int16
- **DefaultValue**: 0
- **ParameterValue**: Int16
- **PipelineInput**: false
- **Position**: 1
- **Required**: true
## Examples 


###  Example 1 
```PowerShell
Get-AeriesReportCardMarkingPeriod -SchoolCode 994
```

This will return all Report Card Marking Periods from Aeries at School 994











## [Get-AeriesSchedulingSection]
## Synopsis
Get Scheduling Sections from Aeries 

## Syntax
```PowerShell
Get-AeriesSchedulingSection [-SchoolCode] <Int16> [[-SectionNumber] <Int16>] [<CommonParameters>]
```
## Description
The Get-AeriesSchedulingSection cmdlet is used to retrieve a filtered set or all Scheduling Sections from Aeries

## Parameters
### SchoolCode


- **Type**: Int16
- **DefaultValue**: 0
- **ParameterValue**: Int16
- **PipelineInput**: false
- **Position**: 1
- **Required**: true
### SectionNumber


- **Type**: Int16
- **DefaultValue**: 0
- **ParameterValue**: Int16
- **PipelineInput**: false
- **Position**: 2
- **Required**: false
## Examples 


###  Example 1 
```PowerShell
Get-AeriesSchedulingSection -SchoolCode 994
```

This will return all Scheduling Sections for School Code 994 from Aeries












###  Example 2 
```PowerShell
Get-AeriesSchedulingSection -SchoolCode 994 -SectionNumber 43
```

This will return the Scheduling Sections for Section 43 from School Code 994 from Aeries











## [Get-AeriesSchool]
## Synopsis
Get a specific school or all schools from Aeries 

## Syntax
```PowerShell
Get-AeriesSchool [[-SchoolCode] <Int16>] [<CommonParameters>]
```
## Description
The Get-AeriesSchoolInformation cmdlet is used to retrieve a specific school or all schools from Aeries

## Parameters
### SchoolCode


- **Type**: Int16
- **DefaultValue**: 0
- **ParameterValue**: Int16
- **PipelineInput**: false
- **Position**: 1
- **Required**: false
## Examples 


###  Example 1 
```PowerShell
Get-AeriesSchoolInformation
```

This will return all schools from Aeries












###  Example 2 
```PowerShell
Get-AeriesSchoolInformation -SchoolCode 994
```

This will return the requested school from Aeries











## [Get-AeriesSchoolCalendar]
## Synopsis
Get Terms from Aeries for a specific School 

## Syntax
```PowerShell
Get-AeriesSchoolCalendar [[-SchoolCode] <Int16>] [<CommonParameters>]
```
## Description
The Get-AeriesSchoolCalendar cmdlet is used to retrieve a specific schools terms from Aeries

## Parameters
### SchoolCode


- **Type**: Int16
- **DefaultValue**: 0
- **ParameterValue**: Int16
- **PipelineInput**: false
- **Position**: 1
- **Required**: false
## Examples 


###  Example 1 
```PowerShell
Get-AeriesSchoolCalendar -SchoolCode 994
```

This will return Terms for School 994 from Aeries











## [Get-AeriesSchoolSupplemental]
## Synopsis
Get School Supplemental from Aeries 

## Syntax
```PowerShell
Get-AeriesSchoolSupplemental [-SchoolCode] <Int16> [[-StudentID] <Int32>] [<CommonParameters>]
```
## Description
The Get-AeriesSchoolSupplemental cmdlet is used to retrieve School Supplemental for all or a specific Student from Aeries

## Parameters
### SchoolCode


- **Type**: Int16
- **DefaultValue**: 0
- **ParameterValue**: Int16
- **PipelineInput**: false
- **Position**: 1
- **Required**: true
### StudentID


- **Type**: Int32
- **DefaultValue**: 0
- **ParameterValue**: Int32
- **PipelineInput**: false
- **Position**: 2
- **Required**: false
## Examples 


###  Example 1 
```PowerShell
Get-AeriesSchoolSupplemental -SchoolCode 994
```

This will return all School Supplemental for all Students at the specified School Code from Aeries












###  Example 2 
```PowerShell
Get-AeriesSchoolSupplemental -SchoolCode 994 -StudentID 99400001
```

This will return all School Supplemental for the specific Student ID at the specified School Code from Aeries











## [Get-AeriesSchoolTerms]
## Synopsis
Get Terms from Aeries for a specific School 

## Syntax
```PowerShell
Get-AeriesSchoolTerms [-SchoolCode] <Int16> [<CommonParameters>]
```
## Description
The Get-AeriesSchoolTerms cmdlet is used to retrieve a specific schools terms from Aeries

## Parameters
### SchoolCode


- **Type**: Int16
- **DefaultValue**: 0
- **ParameterValue**: Int16
- **PipelineInput**: false
- **Position**: 1
- **Required**: true
## Examples 


###  Example 1 
```PowerShell
Get-AeriesSchoolTerms -SchoolCode 994
```

This will return Terms for School 994 from Aeries











## [Get-AeriesSection]
## Synopsis
Get Sections from Aeries 

## Syntax
```PowerShell
Get-AeriesSection [-SchoolCode] <Int16> [[-SectionNumber] <Int16>] [<CommonParameters>]
```
## Description
The Get-AeriesSection cmdlet is used to retrieve a filtered set or all Sections from Aeries

## Parameters
### SchoolCode


- **Type**: Int16
- **DefaultValue**: 0
- **ParameterValue**: Int16
- **PipelineInput**: false
- **Position**: 1
- **Required**: true
### SectionNumber


- **Type**: Int16
- **DefaultValue**: 0
- **ParameterValue**: Int16
- **PipelineInput**: false
- **Position**: 2
- **Required**: false
## Examples 


###  Example 1 
```PowerShell
Get-AeriesSection -SchoolCode 994
```

This will return all Sections for School Code 994 from Aeries












###  Example 2 
```PowerShell
Get-AeriesSection -SchoolCode 994 -SectionNumber 43
```

This will return the Sections for Section 43 from School Code 994 from Aeries











## [Get-AeriesSectionDataChanges]
## Synopsis
Get Course Data Changes from Aeries 

## Syntax
```PowerShell
Get-AeriesSectionDataChanges [-DateTime] <DateTime> [<CommonParameters>]
```
## Description
The Get-AeriesSectionDataChanges cmdlet is used to retrieve all Section Data Changes from Aeries since a given date

## Parameters
### DateTime

Date Object to use for filters





- **Type**: DateTime
- **ParameterValue**: DateTime
- **PipelineInput**: false
- **Position**: 1
- **Required**: true
## Examples 


###  Example 1 
```PowerShell
Get-AeriesSectionDataChanges -DateTime (Get-Date "2021-04-09 9:00AM")
```

This will return the requested Section Data Changes from Aeries











## [Get-AeriesSectionRoster]
## Synopsis
Get Section Class Roster from Aeries 

## Syntax
```PowerShell
Get-AeriesSectionRoster [-SchoolCode] <Int16> [-SectionNumber] <Int16> [<CommonParameters>]
```
## Description
The Get-AeriesSectionRoster cmdlet is used to retrieve a filtered set or all Section Class Roster from Aeries

## Parameters
### SchoolCode


- **Type**: Int16
- **DefaultValue**: 0
- **ParameterValue**: Int16
- **PipelineInput**: false
- **Position**: 1
- **Required**: true
### SectionNumber


- **Type**: Int16
- **DefaultValue**: 0
- **ParameterValue**: Int16
- **PipelineInput**: false
- **Position**: 2
- **Required**: true
## Examples 


###  Example 1 
```PowerShell
Get-AeriesSectionRoster -SchoolCode 994 -SectionNumber 43
```

This will return the Section Class Roster for Section 43 from School Code 994 from Aeries











## [Get-AeriesSectionRosterDataChanges]
## Synopsis
Get Section Roster Data Changes from Aeries 

## Syntax
```PowerShell
Get-AeriesSectionRosterDataChanges [-DateTime] <DateTime> [<CommonParameters>]
```
## Description
The Get-AeriesSectionRosterDataChanges cmdlet is used to retrieve all Section Roster Data Changes from Aeries since a given date

## Parameters
### DateTime

Date Object to use for filters





- **Type**: DateTime
- **ParameterValue**: DateTime
- **PipelineInput**: false
- **Position**: 1
- **Required**: true
## Examples 


###  Example 1 
```PowerShell
Get-AeriesSectionRosterDataChanges -DateTime (Get-Date "2021-04-09 9:00AM")
```

This will return the requested Section Roster Data Changes from Aeries











## [Get-AeriesStaff]
## Synopsis
Get Staff records from Aeries 

## Syntax
```PowerShell
Get-AeriesStaff [[-StaffID] <Int32>] [[-HRID] <String>] [<CommonParameters>]
```
## Description
The Get-AeriesStaff cmdlet is used to retrieve one or all Staff records from Aeries

## Parameters
### StaffID


- **Type**: Int32
- **DefaultValue**: 0
- **ParameterValue**: Int32
- **PipelineInput**: false
- **Position**: 1
- **Required**: false
### HRID


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 2
- **Required**: false
## Examples 


###  Example 1 
```PowerShell
Get-AeriesStaff
```

This will return all Staff records from Aeries












###  Example 2 
```PowerShell
Get-AeriesStaff -StaffID 994605
```

This will return the Staff record for Staff ID 994605 from Aeries












###  Example 3 
```PowerShell
Get-AeriesStaff -HRID "SomeOtherID"
```

This will return the Staff record for HR ID "SomeOtherID" from Aeries











## [Get-AeriesStaffAssignment]
## Synopsis
Get Staff Assignments from Aeries 

## Syntax
```PowerShell
Get-AeriesStaffAssignment [-StaffID] <Int32> [[-AssignmentType] <Object>] [[-Sequence] <Int16>] [[-Date] <DateTime>] [<CommonParameters>]
```
## Description
The Get-AeriesStaffAssignment cmdlet is used to retrieve one or more Staff Assignment something from Aeries

## Parameters
### StaffID


- **Type**: Int32
- **DefaultValue**: 0
- **ParameterValue**: Int32
- **PipelineInput**: false
- **Position**: 1
- **Required**: true
### AssignmentType


- **Type**: Object
- **ParameterValue**: Object
- **PipelineInput**: false
- **Position**: 2
- **Required**: false
### Sequence


- **Type**: Int16
- **DefaultValue**: 0
- **ParameterValue**: Int16
- **PipelineInput**: false
- **Position**: 3
- **Required**: false
### Date


- **Type**: DateTime
- **ParameterValue**: DateTime
- **PipelineInput**: false
- **Position**: 4
- **Required**: false
## Examples 


###  Example 1 
```PowerShell
Get-AeriesStaffAssignment -StaffID 1
```

This will return all Staff Assignments for Staff ID 1 from Aeries












###  Example 2 
```PowerShell
Get-AeriesStaffAssignment -StaffID 1 -AssignmentType "classified"
```

This will return all Staff Assignments for Staff ID 1 that match Assignment Type of "classified" from Aeries












###  Example 3 
```PowerShell
Get-AeriesStaffAssignment -StaffID 1 -AssignmentType "classified" -Sequence 1
```

This will return all Staff Assignments for Staff ID 1 that match Assignment Type of "classified" and Sequence Number 1 from Aeries












###  Example 4 
```PowerShell
Get-AeriesStaffAssignment -StaffID 1 -AssignmentType "classified" -Date (Get-Date "2021-04-13")
```

This will return all Staff Assignments for Staff ID 1 that match Assignment Type of "classified" and were effective on 04/13/2021 from Aeries











## [Get-AeriesStaffClass]
## Synopsis
Get Staff Classes/Sections from Aeries 

## Syntax
```PowerShell
Get-AeriesStaffClass [-StaffID] <Int32> [<CommonParameters>]
```
## Description
The Get-AeriesStaffClass cmdlet is used to retrieve a filtered set or all Staff Classes/Sections from Aeries

## Parameters
### StaffID


- **Type**: Int32
- **DefaultValue**: 0
- **ParameterValue**: Int32
- **PipelineInput**: false
- **Position**: 1
- **Required**: true
## Examples 


###  Example 1 
```PowerShell
Get-AeriesStaffClass -StaffID 994605
```

This will return all Classes/Sections for Staff ID 994605 from Aeries











## [Get-AeriesStaffDataChanges]
## Synopsis
Get Staff Data Changes from Aeries 

## Syntax
```PowerShell
Get-AeriesStaffDataChanges [-DateTime] <DateTime> [<CommonParameters>]
```
## Description
The Get-AeriesStaffDataChanges cmdlet is used to retrieve all Staff Data Changes from Aeries since a given date

## Parameters
### DateTime

Date Object to use for filters





- **Type**: DateTime
- **ParameterValue**: DateTime
- **PipelineInput**: false
- **Position**: 1
- **Required**: true
## Examples 


###  Example 1 
```PowerShell
Get-AeriesStaffDataChanges -DateTime (Get-Date "2021-04-09 9:00AM")
```

This will return Staff Data Changes as of the given Date Time from Aeries











## [Get-AeriesStudent]
## Synopsis
Get one or more Students from Aeries 

## Syntax
```PowerShell
Get-AeriesStudent [-SchoolCode] <Int16> [[-StudentID] <Int32>] [[-StudentNumber] <Int32>] [[-Grade] <String>] [[-StartingRecord] <Int32>] [[-EndingRecord] <Int32>] 
[<CommonParameters>]
```
## Description
The Get-AeriesStudent cmdlet is used to retrieve one or more Students from Aeries

## Parameters
### SchoolCode


- **Type**: Int16
- **DefaultValue**: 0
- **ParameterValue**: Int16
- **PipelineInput**: false
- **Position**: 1
- **Required**: true
### StudentID


- **Type**: Int32
- **DefaultValue**: 0
- **ParameterValue**: Int32
- **PipelineInput**: false
- **Position**: 2
- **Required**: false
### StudentNumber


- **Type**: Int32
- **DefaultValue**: 0
- **ParameterValue**: Int32
- **PipelineInput**: false
- **Position**: 3
- **Required**: false
### Grade


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 4
- **Required**: false
### StartingRecord

The Record-Count value of the first record to return (inclusive)





- **Type**: Int32
- **DefaultValue**: 0
- **ParameterValue**: Int32
- **PipelineInput**: false
- **Position**: 5
- **Required**: false
### EndingRecord

The Record-Count value of the last record to return (inclusive)





- **Type**: Int32
- **DefaultValue**: 0
- **ParameterValue**: Int32
- **PipelineInput**: false
- **Position**: 6
- **Required**: false
## Examples 


###  Example 1 
```PowerShell
Get-AeriesStudent -SchoolCode 994
```

This will return all Students from Aeries at School 994












###  Example 2 
```PowerShell
Get-AeriesStudent -SchoolCode 994 -Grade 9
```

This will return all Stduents from Aeries at School 994 and Grade 9











## [Get-AeriesStudentAttendance]
## Synopsis
Get Attendace from Aeries 

## Syntax
```PowerShell
Get-AeriesStudentAttendance [-SchoolCode] <Int16> [[-StudentID] <Int32>] [[-StartDate] <DateTime>] [[-EndDate] <DateTime>] [<CommonParameters>]
```
## Description
The Get-AeriesStudentAttendance cmdlet is used to retrieve a specific or all of Student Attendance from Aeries

## Parameters
### SchoolCode


- **Type**: Int16
- **DefaultValue**: 0
- **ParameterValue**: Int16
- **PipelineInput**: false
- **Position**: 1
- **Required**: true
### StudentID


- **Type**: Int32
- **DefaultValue**: 0
- **ParameterValue**: Int32
- **PipelineInput**: false
- **Position**: 2
- **Required**: false
### StartDate

The earliest date of attendance to include (inclusive)





- **Type**: DateTime
- **ParameterValue**: DateTime
- **PipelineInput**: false
- **Position**: 3
- **Required**: false
### EndDate

The latest date of attendance to include (inclusive)





- **Type**: DateTime
- **ParameterValue**: DateTime
- **PipelineInput**: false
- **Position**: 4
- **Required**: false
## Examples 


###  Example 1 
```PowerShell
Get-AeriesStudentAttendance
```

This will return all Student Attendace from Aeries












###  Example 2 
```PowerShell
Get-AeriesStudentAttendance -SchoolCode 994
```

This will return the requested Attendace from Aeries for School Code 994












###  Example 3 
```PowerShell
Get-AeriesStudentAttendance -SchoolCode 994 -StudentID 99400001 -StartDate (Get-Date "2020-08-01") -EndDate (Get-Date "2021-07-31")
```

This will return the requested Attendance from Aeries for Student ID 99400001, School Code 994, Start Date of 08/01/2020 and End Date 07/31/2021











## [Get-AeriesStudentClassSchedule]
## Synopsis
Get Student Class Schedules from Aeries 

## Syntax
```PowerShell
Get-AeriesStudentClassSchedule [-SchoolCode] <Int16> [[-StudentID] <Int32>] [<CommonParameters>]
```
## Description
The Get-AeriesStudentClassSchedule cmdlet is used to retrieve a filtered set or all Student Class Schedules from Aeries

## Parameters
### SchoolCode


- **Type**: Int16
- **DefaultValue**: 0
- **ParameterValue**: Int16
- **PipelineInput**: false
- **Position**: 1
- **Required**: true
### StudentID


- **Type**: Int32
- **DefaultValue**: 0
- **ParameterValue**: Int32
- **PipelineInput**: false
- **Position**: 2
- **Required**: false
## Examples 


###  Example 1 
```PowerShell
Get-AeriesStudentClassSchedule -SchoolCode 994
```

This will return all Student Class Schedules for School Code 994 from Aeries












###  Example 2 
```PowerShell
Get-AeriesStudentClassSchedule -SchoolCode 994 -StudentID 99400001
```

This will return the Student Class Schedules for Student ID 99400001 from School Code 994 from Aeries











## [Get-AeriesStudentCollegeTest]
## Synopsis
Get College Tests from Aeries 

## Syntax
```PowerShell
Get-AeriesStudentCollegeTest [-SchoolCode] <Int16> [[-StudentID] <Int32>] [<CommonParameters>]
```
## Description
The Get-AeriesStudentCollegeTest cmdlet is used to retrieve College Tests for a specific Student from Aeries

## Parameters
### SchoolCode


- **Type**: Int16
- **DefaultValue**: 0
- **ParameterValue**: Int16
- **PipelineInput**: false
- **Position**: 1
- **Required**: true
### StudentID


- **Type**: Int32
- **DefaultValue**: 0
- **ParameterValue**: Int32
- **PipelineInput**: false
- **Position**: 2
- **Required**: false
## Examples 


###  Example 1 
```PowerShell
Get-AeriesStudentCollegeTest -SchoolCode 994 -StudentID 99400001
```

This will return all College Tests for the specific Student ID at the specified School Code from Aeries











## [Get-AeriesStudentDataChanges]
## Synopsis
Get Student Data Changes from Aeries 

## Syntax
```PowerShell
Get-AeriesStudentDataChanges [-DataArea] <String> [-DateTime] <DateTime> [<CommonParameters>]
```
## Description
The Get-AeriesStudentDataChanges cmdlet is used to retrieve all Student Data Changes from Aeries since a given date

## Parameters
### DataArea


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 1
- **Required**: true
### DateTime

Date Object to use for filters





- **Type**: DateTime
- **ParameterValue**: DateTime
- **PipelineInput**: false
- **Position**: 2
- **Required**: true
## Examples 


###  Example 1 
```PowerShell
Get-AeriesStudentDataChanges -DataArea "student" -DateTime (Get-Date "2021-04-09 9:00AM")
```

This will return the requested something from Aeries











## [Get-AeriesStudentEnrollmentHistory]
## Synopsis
Get Enrollment History from Aeries 

## Syntax
```PowerShell
Get-AeriesStudentEnrollmentHistory [[-SchoolCode] <Int16>] [[-StudentID] <Int32>] [[-AcademicYear] <String>] [<CommonParameters>]
```
## Description
The Get-AeriesStudentEnrollmentHistory cmdlet is used to retrieve a specific or all of Student Enrollment Histories from Aeries

## Parameters
### SchoolCode


- **Type**: Int16
- **DefaultValue**: 0
- **ParameterValue**: Int16
- **PipelineInput**: false
- **Position**: 1
- **Required**: false
### StudentID


- **Type**: Int32
- **DefaultValue**: 0
- **ParameterValue**: Int32
- **PipelineInput**: false
- **Position**: 2
- **Required**: false
### AcademicYear

Academic year (2017 for 2017-2018)





- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 3
- **Required**: false
## Examples 


###  Example 1 
```PowerShell
Get-AeriesStudentEnrollmentHistory
```

This will return all Student Enrollment Histories from Aeries












###  Example 2 
```PowerShell
Get-AeriesStudentEnrollmentHistory -StudentID 99400001
```

This will return all Enrollment Histories from Aeries for Student ID 99400001












###  Example 3 
```PowerShell
Get-AeriesStudentEnrollmentHistory -StudentID 99400001 -AcademicYear 2020
```

This will return all Enrollment Histories from Aeries for Student ID 99400001 and Academic Year 2020-2021












###  Example 4 
```PowerShell
Get-AeriesStudentEnrollmentHistory -SchoolCode 994
```

This will return all Enrollment Histories from Aeries for School Code 994












###  Example 5 
```PowerShell
Get-AeriesStudentEnrollmentHistory -SchoolCode 994 -AcademicYear 2020
```

This will return all Enrollment Histories from Aeries for School Code 994 and Academic Year 2020-2021












###  Example 6 
```PowerShell
Get-AeriesStudentEnrollmentHistory -SchoolCode 994 -StudentID 99400001 -AcademicYear 2020
```

This will return all Enrollment Histories from Aeries for Student ID 99400001 at School Code 994 for Academic Year 2020











## [Get-AeriesStudentExtended]
## Synopsis
Get one or more Students Extended Information from Aeries 

## Syntax
```PowerShell
Get-AeriesStudentExtended [-SchoolCode] <Int16> [[-StudentID] <Int32>] [[-StudentNumber] <Int32>] [[-Grade] <String>] [[-StartingRecord] <Int32>] [[-EndingRecord] 
<Int32>] [<CommonParameters>]
```
## Description
The Get-AeriesStudentExtended cmdlet is used to retrieve one or more Students Extended Information from Aeries

## Parameters
### SchoolCode


- **Type**: Int16
- **DefaultValue**: 0
- **ParameterValue**: Int16
- **PipelineInput**: false
- **Position**: 1
- **Required**: true
### StudentID


- **Type**: Int32
- **DefaultValue**: 0
- **ParameterValue**: Int32
- **PipelineInput**: false
- **Position**: 2
- **Required**: false
### StudentNumber


- **Type**: Int32
- **DefaultValue**: 0
- **ParameterValue**: Int32
- **PipelineInput**: false
- **Position**: 3
- **Required**: false
### Grade


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 4
- **Required**: false
### StartingRecord

The Record-Count value of the first record to return (inclusive)





- **Type**: Int32
- **DefaultValue**: 0
- **ParameterValue**: Int32
- **PipelineInput**: false
- **Position**: 5
- **Required**: false
### EndingRecord

The Record-Count value of the last record to return (inclusive)





- **Type**: Int32
- **DefaultValue**: 0
- **ParameterValue**: Int32
- **PipelineInput**: false
- **Position**: 6
- **Required**: false
## Examples 


###  Example 1 
```PowerShell
Get-AeriesStudentExtended -SchoolCode 994
```

This will return all Students Extended Information from Aeries at School 994












###  Example 2 
```PowerShell
Get-AeriesStudentExtended -SchoolCode 994 -Grade 9
```

This will return all Stduents Extended Information from Aeries at School 994 and Grade 9











## [Get-AeriesStudentGPA]
## Synopsis
Get one or more Students GPAs from Aeries 

## Syntax
```PowerShell
Get-AeriesStudentGPA [-SchoolCode] <Int16> [[-StudentID] <Int32>] [[-StartingRecord] <Int32>] [[-EndingRecord] <Int32>] [<CommonParameters>]
```
## Description
The Get-AeriesStudentGPA cmdlet is used to retrieve GPAs for all or a specific Student from Aeries

## Parameters
### SchoolCode


- **Type**: Int16
- **DefaultValue**: 0
- **ParameterValue**: Int16
- **PipelineInput**: false
- **Position**: 1
- **Required**: true
### StudentID


- **Type**: Int32
- **DefaultValue**: 0
- **ParameterValue**: Int32
- **PipelineInput**: false
- **Position**: 2
- **Required**: false
### StartingRecord

The Record-Count value of the first record to return (inclusive)





- **Type**: Int32
- **DefaultValue**: 0
- **ParameterValue**: Int32
- **PipelineInput**: false
- **Position**: 3
- **Required**: false
### EndingRecord

The Record-Count value of the last record to return (inclusive)





- **Type**: Int32
- **DefaultValue**: 0
- **ParameterValue**: Int32
- **PipelineInput**: false
- **Position**: 4
- **Required**: false
## Examples 


###  Example 1 
```PowerShell
Get-AeriesStudentGPA -SchoolCode 994
```

This will return all Student GPAs from Aeries at School 994












###  Example 2 
```PowerShell
Get-AeriesStudentGPA -SchoolCode 994 -StudentID 99400001
```

This will return the GPAs for School 994 and Student ID 99400001











## [Get-AeriesStudentGraduationStatus]
## Synopsis
Get one or more Students Graduation Status from Aeries 

## Syntax
```PowerShell
Get-AeriesStudentGraduationStatus [-SchoolCode] <Int16> [[-StudentID] <Int32>] [[-Grade] <String>] [[-StartingRecord] <Int32>] [[-EndingRecord] <Int32>] 
[<CommonParameters>]
```
## Description
The Get-AeriesStudentGraduationStatus cmdlet is used to retrieve Graduation Status for all or a specific Student from Aeries

## Parameters
### SchoolCode


- **Type**: Int16
- **DefaultValue**: 0
- **ParameterValue**: Int16
- **PipelineInput**: false
- **Position**: 1
- **Required**: true
### StudentID


- **Type**: Int32
- **DefaultValue**: 0
- **ParameterValue**: Int32
- **PipelineInput**: false
- **Position**: 2
- **Required**: false
### Grade


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 3
- **Required**: false
### StartingRecord

The Record-Count value of the first record to return (inclusive)





- **Type**: Int32
- **DefaultValue**: 0
- **ParameterValue**: Int32
- **PipelineInput**: false
- **Position**: 4
- **Required**: false
### EndingRecord

The Record-Count value of the last record to return (inclusive)





- **Type**: Int32
- **DefaultValue**: 0
- **ParameterValue**: Int32
- **PipelineInput**: false
- **Position**: 5
- **Required**: false
## Examples 


###  Example 1 
```PowerShell
Get-AeriesStudentGraduationStatus -SchoolCode 994
```

This will return all Student Graduation Status from Aeries at School 994












###  Example 2 
```PowerShell
Get-AeriesStudentGraduationStatus -SchoolCode 994 -StudentID 99400001
```

This will return the Graduation Status for School 994 and Student ID 99400001











## [Get-AeriesStudentGroup]
## Synopsis
Get Student Groups from Aeries 

## Syntax
```PowerShell
Get-AeriesStudentGroup [-SchoolCode] <Int16> [<CommonParameters>]
```
## Description
The Get-AeriesStudentGroup cmdlet is used to retrieve Student Groups for all Students from Aeries

## Parameters
### SchoolCode


- **Type**: Int16
- **DefaultValue**: 0
- **ParameterValue**: Int16
- **PipelineInput**: false
- **Position**: 1
- **Required**: true
## Examples 


###  Example 1 
```PowerShell
Get-AeriesStudentGroup -SchoolCode 994
```

This will return all Student Groups for all Students at the specified School Code from Aeries











## [Get-AeriesStudentPicture]
## Synopsis
Get Student Picture from Aeries 

## Syntax
```PowerShell
Get-AeriesStudentPicture [-SchoolCode] <Int16> [[-StudentID] <Int32>] [[-StartingRecord] <Int32>] [[-EndingRecord] <Int32>] [<CommonParameters>]
```
## Description
The Get-AeriesStudentPicture cmdlet is used to retrieve Student Picture for all or a specific Student from Aeries

## Parameters
### SchoolCode


- **Type**: Int16
- **DefaultValue**: 0
- **ParameterValue**: Int16
- **PipelineInput**: false
- **Position**: 1
- **Required**: true
### StudentID


- **Type**: Int32
- **DefaultValue**: 0
- **ParameterValue**: Int32
- **PipelineInput**: false
- **Position**: 2
- **Required**: false
### StartingRecord

The Record-Count value of the first record to return (inclusive)





- **Type**: Int32
- **DefaultValue**: 0
- **ParameterValue**: Int32
- **PipelineInput**: false
- **Position**: 3
- **Required**: false
### EndingRecord

The Record-Count value of the last record to return (inclusive)





- **Type**: Int32
- **DefaultValue**: 0
- **ParameterValue**: Int32
- **PipelineInput**: false
- **Position**: 4
- **Required**: false
## Examples 


###  Example 1 
```PowerShell
Get-AeriesStudentPicture -SchoolCode 994
```

This will return all Student Picture for all Students at the specified School Code from Aeries












###  Example 2 
```PowerShell
Get-AeriesStudentPicture -SchoolCode 994 -StudentID 99400001
```

This will return all Student Picture for the specific Student ID at the specified School Code from Aeries











## [Get-AeriesStudentProgram]
## Synopsis
Get Programs from Aeries 

## Syntax
```PowerShell
Get-AeriesStudentProgram [-SchoolCode] <Int16> [[-StudentID] <Int32>] [[-Code] <String>] [<CommonParameters>]
```
## Description
The Get-AeriesStudentProgram cmdlet is used to retrieve Programs for all or a specific Student from Aeries

## Parameters
### SchoolCode


- **Type**: Int16
- **DefaultValue**: 0
- **ParameterValue**: Int16
- **PipelineInput**: false
- **Position**: 1
- **Required**: true
### StudentID


- **Type**: Int32
- **DefaultValue**: 0
- **ParameterValue**: Int32
- **PipelineInput**: false
- **Position**: 2
- **Required**: false
### Code

Program to limit results to





- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 3
- **Required**: false
## Examples 


###  Example 1 
```PowerShell
Get-AeriesStudentProgram -SchoolCode 994
```

This will return all Programs for all Students at the given School Code from Aeries












###  Example 2 
```PowerShell
Get-AeriesStudentProgram -SchoolCode 994 -StudentID 99400001
```

This will return all Programs for the given Student ID at the given School Code from Aeries











## [Get-AeriesStudentReportCard]
## Synopsis
Get one or more Students Report Cards from Aeries 

## Syntax
```PowerShell
Get-AeriesStudentReportCard [-SchoolCode] <Int16> [[-StudentID] <Int32>] [<CommonParameters>]
```
## Description
The Get-AeriesStudentReportCard cmdlet is used to retrieve Report Cards for all or a specific Student from Aeries

## Parameters
### SchoolCode


- **Type**: Int16
- **DefaultValue**: 0
- **ParameterValue**: Int16
- **PipelineInput**: false
- **Position**: 1
- **Required**: true
### StudentID


- **Type**: Int32
- **DefaultValue**: 0
- **ParameterValue**: Int32
- **PipelineInput**: false
- **Position**: 2
- **Required**: false
## Examples 


###  Example 1 
```PowerShell
Get-AeriesStudentReportCard -SchoolCode 994
```

This will return all Student Report Cards from Aeries at School 994












###  Example 2 
```PowerShell
Get-AeriesStudentReportCard -SchoolCode 994 -StudentID 99400001
```

This will return the Report Cards for School 994 and Student ID 99400001











## [Get-AeriesStudentTest]
## Synopsis
Get Tests from Aeries 

## Syntax
```PowerShell
Get-AeriesStudentTest [-StudentID] <Int32> [<CommonParameters>]
```
## Description
The Get-AeriesStudentTest cmdlet is used to retrieve Tests for a specific Student from Aeries

## Parameters
### StudentID


- **Type**: Int32
- **DefaultValue**: 0
- **ParameterValue**: Int32
- **PipelineInput**: false
- **Position**: 1
- **Required**: true
## Examples 


###  Example 1 
```PowerShell
Get-AeriesStudentTest -StudentID 99400001
```

This will return all Tests for the specific Student ID from Aeries











## [Get-AeriesStudentTranscript]
## Synopsis
Get one or more Students Transcript from Aeries 

## Syntax
```PowerShell
Get-AeriesStudentTranscript [-SchoolCode] <Int16> [[-StudentID] <Int32>] [[-StartingRecord] <Int32>] [[-EndingRecord] <Int32>] [<CommonParameters>]
```
## Description
The Get-AeriesStudentTranscript cmdlet is used to retrieve Transcript for all or a specific Student from Aeries

## Parameters
### SchoolCode


- **Type**: Int16
- **DefaultValue**: 0
- **ParameterValue**: Int16
- **PipelineInput**: false
- **Position**: 1
- **Required**: true
### StudentID


- **Type**: Int32
- **DefaultValue**: 0
- **ParameterValue**: Int32
- **PipelineInput**: false
- **Position**: 2
- **Required**: false
### StartingRecord

The Record-Count value of the first record to return (inclusive)





- **Type**: Int32
- **DefaultValue**: 0
- **ParameterValue**: Int32
- **PipelineInput**: false
- **Position**: 3
- **Required**: false
### EndingRecord

The Record-Count value of the last record to return (inclusive)





- **Type**: Int32
- **DefaultValue**: 0
- **ParameterValue**: Int32
- **PipelineInput**: false
- **Position**: 4
- **Required**: false
## Examples 


###  Example 1 
```PowerShell
Get-AeriesStudentTranscript -SchoolCode 994
```

This will return all Student Transcript from Aeries at School 994












###  Example 2 
```PowerShell
Get-AeriesStudentTranscript -SchoolCode 994 -StudentID 99400001
```

This will return the Transcript for School 994 and Student ID 99400001











## [Get-AeriesSystemInfo]
## Synopsis
Get the System Info for Aeries 

## Syntax
```PowerShell
Get-AeriesSystemInfo [<CommonParameters>]
```
## Description
The Get-AeriesSystemInfo cmdlet is used to retrieve the System Info for Aeries

## Examples 


###  Example 1 
```PowerShell
Get-AeriesSystemInfo
```

This will return the System Info for Aeries











## [Get-AeriesTeacher]
## Synopsis
Get Teacher record from Aeries 

## Syntax
```PowerShell
Get-AeriesTeacher [[-SchoolCode] <Int16>] [[-TeacherNumber] <Int16>] [[-StaffID] <Int32>] [<CommonParameters>]
```
## Description
The Get-AeriesTeacher cmdlet is used to retrieve one or all Teacher records per School Code from Aeries

## Parameters
### SchoolCode


- **Type**: Int16
- **DefaultValue**: 0
- **ParameterValue**: Int16
- **PipelineInput**: false
- **Position**: 1
- **Required**: false
### TeacherNumber


- **Type**: Int16
- **DefaultValue**: -1
- **ParameterValue**: Int16
- **PipelineInput**: false
- **Position**: 2
- **Required**: false
### StaffID


- **Type**: Int32
- **DefaultValue**: 0
- **ParameterValue**: Int32
- **PipelineInput**: false
- **Position**: 3
- **Required**: false
## Examples 


###  Example 1 
```PowerShell
Get-AeriesTeacher -SchoolCode 994
```

This will return all Teacher records for School Code 994 from Aeries












###  Example 2 
```PowerShell
Get-AeriesTeacher -SchoolCode 994 -TeacherNumber 605
```

This will return the Teacher record for School Code 994 and Teacher Number 605 from Aeries












###  Example 3 
```PowerShell
Get-AeriesTeacher -StaffID 994605
```

This will return the Teacher records for Staff ID 994605 from Aeries











## [Initialize-AeriesApi]
## Synopsis
Initialize and prepare for Aeries API calls 

## Syntax
```PowerShell
Initialize-AeriesApi [-URL] <String> [-Certificate] <String> [[-DatabaseYear] <String>] [[-UserAgent] <String>] [<CommonParameters>]
```
## Description
The Initialize-AeriesApi cmdlet is used to setup the necessary information for Aeries API calls

## Parameters
### URL

Base URL for Aeries API





- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 1
- **Required**: true
### Certificate

The certificate to perform the requests





- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: true (ByValue)
- **Position**: 2
- **Required**: true
### DatabaseYear

The DatabaseYear to utilize
If provided, must be 4 characters





- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 3
- **Required**: false
### UserAgent

User Agent to use for Requests





- **Type**: String
- **DefaultValue**: PowerShell AeriesApi Module
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 4
- **Required**: false
## Examples 


###  Example 1 
```PowerShell
Initialize-AeriesApi -URL "https://demo.aeries.net/aeries" -Certificate "abcdefghijklmnopqrstuvwxyz0123456789"
```

This will initialize the link to an Aeries Instance for API calls











## [Initialize-AeriesPreEnrollActive]
## Synopsis
Initialize a Pre-Enrollment for an Active Student 

## Syntax
```PowerShell
Initialize-AeriesPreEnrollActive [-StudentID] <Int32> [<CommonParameters>]
```
## Description
The Initialize-AeriesPreEnrollActive cmdlet is used to Initialize a Pre-Enrollment record for a given Student ID in Aeries

## Parameters
### StudentID


- **Type**: Int32
- **DefaultValue**: 0
- **ParameterValue**: Int32
- **PipelineInput**: false
- **Position**: 1
- **Required**: true
## Examples 


###  Example 1 
```PowerShell
Initialize-AeriesPreEnrollActive -StudentID 99400001
```

This will initialize a Pre Enrollment for the given Student ID in Aeries











## [Initialize-AeriesPreEnrollInactive]
## Synopsis
Initialize a Pre-Enrollment for an Inactive Student 

## Syntax
```PowerShell
Initialize-AeriesPreEnrollInactive [-SchoolCode] <Int16> [[-StudentID] <Int32>] [<CommonParameters>]
```
## Description
The Initialize-AeriesPreEnrollInactive cmdlet is used to Initialize a Pre-Enrollment record for a given Student ID in Aeries

## Parameters
### SchoolCode


- **Type**: Int16
- **DefaultValue**: 0
- **ParameterValue**: Int16
- **PipelineInput**: false
- **Position**: 1
- **Required**: true
### StudentID


- **Type**: Int32
- **DefaultValue**: 0
- **ParameterValue**: Int32
- **PipelineInput**: false
- **Position**: 2
- **Required**: false
## Examples 


###  Example 1 
```PowerShell
Initialize-AeriesPreEnrollInactive -SchoolCode 994 -StudentID 99400001
```

This will initialize a Pre Enrollment for the given Student ID in Aeries











## [Remove-AeriesActivity]
## Synopsis
Remove an Activity/Award to Aeries 

## Syntax
```PowerShell
Remove-AeriesActivity [-SchoolCode] <Int16> [-StudentID] <Int32> [[-Sequence] <Int16>] [-WhatIf] [-Confirm] [<CommonParameters>]
```
## Description
The Remove-AeriesActivity cmdlet is used to remove an Activity/Award in Aeries for a given StudentID, SchoolCode and Sequence

## Parameters
### SchoolCode


- **Type**: Int16
- **DefaultValue**: 0
- **ParameterValue**: Int16
- **PipelineInput**: false
- **Position**: 1
- **Required**: true
### StudentID


- **Type**: Int32
- **DefaultValue**: 0
- **ParameterValue**: Int32
- **PipelineInput**: false
- **Position**: 2
- **Required**: true
### Sequence


- **Type**: Int16
- **DefaultValue**: 0
- **ParameterValue**: Int16
- **PipelineInput**: false
- **Position**: 3
- **Required**: false
### WhatIf


- **Type**: SwitchParameter
- **ParameterValue**: SwitchParameter
- **PipelineInput**: false
- **Position**: named
- **Required**: false
### Confirm


- **Type**: SwitchParameter
- **ParameterValue**: SwitchParameter
- **PipelineInput**: false
- **Position**: named
- **Required**: false
## Examples 


###  Example 1 
```PowerShell
Remove-AeriesActivity -SchoolCode 994 -StudentID 99400001 -Sequence 1
```

This will delete an Activity/Award in Aeries for StudentID 99400001 at SchoolCode 994 with Sequence 1











## [Remove-AeriesAlternateCourseRequest]
## Synopsis
Remove an Alternate Course Request from Aeries 

## Syntax
```PowerShell
Remove-AeriesAlternateCourseRequest [-SchoolCode] <Int16> [-StudentID] <Int32> [-Sequence] <Int16> [-WhatIf] [-Confirm] [<CommonParameters>]
```
## Description
The Remove-AeriesAlternateCourseRequest cmdlet is used to remove an Alternate Course Request in Aeries for a given StudentID, SchoolCode and Sequence

## Parameters
### SchoolCode


- **Type**: Int16
- **DefaultValue**: 0
- **ParameterValue**: Int16
- **PipelineInput**: false
- **Position**: 1
- **Required**: true
### StudentID


- **Type**: Int32
- **DefaultValue**: 0
- **ParameterValue**: Int32
- **PipelineInput**: false
- **Position**: 2
- **Required**: true
### Sequence


- **Type**: Int16
- **DefaultValue**: 0
- **ParameterValue**: Int16
- **PipelineInput**: false
- **Position**: 3
- **Required**: true
### WhatIf


- **Type**: SwitchParameter
- **ParameterValue**: SwitchParameter
- **PipelineInput**: false
- **Position**: named
- **Required**: false
### Confirm


- **Type**: SwitchParameter
- **ParameterValue**: SwitchParameter
- **PipelineInput**: false
- **Position**: named
- **Required**: false
## Examples 


###  Example 1 
```PowerShell
Remove-AeriesAlternateCourseRequest -SchoolCode 994 -StudentID 99400001 -Sequence 1
```

This will delete an Alternate Course Request in Aeries for StudentID 99400001 at SchoolCode 994 with Sequence 1











## [Remove-AeriesAuthorization]
## Synopsis
Remove an Authorization in Aeries 

## Syntax
```PowerShell
Remove-AeriesAuthorization [-SchoolCode] <Int16> [-StudentID] <Int32> [[-Sequence] <Int16>] [-WhatIf] [-Confirm] [<CommonParameters>]
```
## Description
The Remove-AeriesAuthorization cmdlet is used to remove an Authorization in Aeries

## Parameters
### SchoolCode


- **Type**: Int16
- **DefaultValue**: 0
- **ParameterValue**: Int16
- **PipelineInput**: false
- **Position**: 1
- **Required**: true
### StudentID


- **Type**: Int32
- **DefaultValue**: 0
- **ParameterValue**: Int32
- **PipelineInput**: false
- **Position**: 2
- **Required**: true
### Sequence


- **Type**: Int16
- **DefaultValue**: 0
- **ParameterValue**: Int16
- **PipelineInput**: false
- **Position**: 3
- **Required**: false
### WhatIf


- **Type**: SwitchParameter
- **ParameterValue**: SwitchParameter
- **PipelineInput**: false
- **Position**: named
- **Required**: false
### Confirm


- **Type**: SwitchParameter
- **ParameterValue**: SwitchParameter
- **PipelineInput**: false
- **Position**: named
- **Required**: false
## Examples 


###  Example 1 
```PowerShell
Remove-AeriesAuthorization -SchoolCode 994 -StudentID 99400001 -Sequence 1
```

This will remove an Authorization in Aeries











## [Remove-AeriesContact]
## Synopsis
Removes a Contact in Aeries 

## Syntax
```PowerShell
Remove-AeriesContact [-StudentID] <Int32> [-Sequence] <Int16> [-WhatIf] [-Confirm] [<CommonParameters>]
```
## Description
The Remove-AeriesContact cmdlet is used to remove a Contact in Aeries for a given StudentID and Sequence Number

## Parameters
### StudentID


- **Type**: Int32
- **DefaultValue**: 0
- **ParameterValue**: Int32
- **PipelineInput**: false
- **Position**: 1
- **Required**: true
### Sequence


- **Type**: Int16
- **DefaultValue**: 0
- **ParameterValue**: Int16
- **PipelineInput**: false
- **Position**: 2
- **Required**: true
### WhatIf


- **Type**: SwitchParameter
- **ParameterValue**: SwitchParameter
- **PipelineInput**: false
- **Position**: named
- **Required**: false
### Confirm


- **Type**: SwitchParameter
- **ParameterValue**: SwitchParameter
- **PipelineInput**: false
- **Position**: named
- **Required**: false
## Examples 


###  Example 1 
```PowerShell
Remove-AeriesContact -StudentID 99400001 -Sequence 1
```

This will remove a Contact in Aeries for StudentID 99400001 with a Sequence Number of 1











## [Remove-AeriesCourseRequest]
## Synopsis
Remove a Course Request from Aeries 

## Syntax
```PowerShell
Remove-AeriesCourseRequest [-SchoolCode] <Int16> [-StudentID] <Int32> [-Sequence] <Int16> [-WhatIf] [-Confirm] [<CommonParameters>]
```
## Description
The Remove-AeriesCourseRequest cmdlet is used to remove a Course Request in Aeries for a given StudentID, SchoolCode and Sequence

## Parameters
### SchoolCode


- **Type**: Int16
- **DefaultValue**: 0
- **ParameterValue**: Int16
- **PipelineInput**: false
- **Position**: 1
- **Required**: true
### StudentID


- **Type**: Int32
- **DefaultValue**: 0
- **ParameterValue**: Int32
- **PipelineInput**: false
- **Position**: 2
- **Required**: true
### Sequence


- **Type**: Int16
- **DefaultValue**: 0
- **ParameterValue**: Int16
- **PipelineInput**: false
- **Position**: 3
- **Required**: true
### WhatIf


- **Type**: SwitchParameter
- **ParameterValue**: SwitchParameter
- **PipelineInput**: false
- **Position**: named
- **Required**: false
### Confirm


- **Type**: SwitchParameter
- **ParameterValue**: SwitchParameter
- **PipelineInput**: false
- **Position**: named
- **Required**: false
## Examples 


###  Example 1 
```PowerShell
Remove-AeriesCourseRequest -SchoolCode 994 -StudentID 99400001 -Sequence 1
```

This will delete a Course Request in Aeries for StudentID 99400001 at SchoolCode 994 with Sequence 1











## [Remove-AeriesSchedulingSection]
## Synopsis
Removes a Scheduling Section in Aeries 

## Syntax
```PowerShell
Remove-AeriesSchedulingSection [-SchoolCode] <Int16> [-SectionNumber] <Int16> [-WhatIf] [-Confirm] [<CommonParameters>]
```
## Description
The Remove-AeriesSchedulingSection cmdlet is used to remove a Scheduling Section in Aeries for a given SchoolCode and SectionNumber

## Parameters
### SchoolCode


- **Type**: Int16
- **DefaultValue**: 0
- **ParameterValue**: Int16
- **PipelineInput**: false
- **Position**: 1
- **Required**: true
### SectionNumber


- **Type**: Int16
- **DefaultValue**: 0
- **ParameterValue**: Int16
- **PipelineInput**: false
- **Position**: 2
- **Required**: true
### WhatIf


- **Type**: SwitchParameter
- **ParameterValue**: SwitchParameter
- **PipelineInput**: false
- **Position**: named
- **Required**: false
### Confirm


- **Type**: SwitchParameter
- **ParameterValue**: SwitchParameter
- **PipelineInput**: false
- **Position**: named
- **Required**: false
## Examples 


###  Example 1 
```PowerShell
Remove-AeriesSchedulingSection -SchoolCode 884 -SectionNumber 1
```

This will remove a Scheduling Section in Aeries for SchoolCode 884 with a SectionNumber 1











## [Remove-AeriesStaffAssignment]
## Synopsis
Removes a Staff Assignment in Aeries 

## Syntax
```PowerShell
Remove-AeriesStaffAssignment -StaffID <Int32> -AssignmentType <String> -StartDate <DateTime> [-WhatIf] [-Confirm] [<CommonParameters>]

Remove-AeriesStaffAssignment -StaffID <Int32> -AssignmentType <String> -Sequence <Int16> [-WhatIf] [-Confirm] [<CommonParameters>]
```
## Description
The Remove-AeriesStaffAssignment cmdlet is used to remove a Staff Assignment in Aeries for a given Staff ID, Assignment Type and Sequence

## Parameters
### StaffID


- **Type**: Int32
- **DefaultValue**: 0
- **ParameterValue**: Int32
- **PipelineInput**: false
- **Position**: named
- **Required**: true
### AssignmentType


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: named
- **Required**: true
### Sequence


- **Type**: Int16
- **DefaultValue**: 0
- **ParameterValue**: Int16
- **PipelineInput**: false
- **Position**: named
- **Required**: true
### StartDate


- **Type**: DateTime
- **ParameterValue**: DateTime
- **PipelineInput**: false
- **Position**: named
- **Required**: true
### WhatIf


- **Type**: SwitchParameter
- **ParameterValue**: SwitchParameter
- **PipelineInput**: false
- **Position**: named
- **Required**: false
### Confirm


- **Type**: SwitchParameter
- **ParameterValue**: SwitchParameter
- **PipelineInput**: false
- **Position**: named
- **Required**: false
## Examples 


###  Example 1 
```PowerShell
Remove-AeriesStaffAssignment -StaffID 1 AssignmentType "classified" -Sequence 1
```

This will remove a classified Staff Assignment in Aeries for StaffID 1 with a Sequence Number of 1











## [Send-AeriesAlert]
## Synopsis
Send an alert to a User/Teacher/Parent/Student in Aeries 

## Syntax
```PowerShell
Send-AeriesAlert [-SchoolCode] <Int16> [-RecipientID] <Int32> [-RecipientType] <String> [-Comment] <String> [[-StudentNumber] <Int32>] [[-StudentID] <Int32>] 
[[-OtherID] <String>] [[-PageID] <String>] [[-AlertType] <String>] [<CommonParameters>]
```
## Description
The Send-AeriesAlert cmdlet is used to send Alerts in Aeries
PageID can be found by searching a pages Source Code in your browser for "data-pageid"
Ex: data-pageid="100019191"

## Parameters
### SchoolCode


- **Type**: Int16
- **DefaultValue**: 0
- **ParameterValue**: Int16
- **PipelineInput**: false
- **Position**: 1
- **Required**: true
### RecipientID


- **Type**: Int32
- **DefaultValue**: 0
- **ParameterValue**: Int32
- **PipelineInput**: false
- **Position**: 2
- **Required**: true
### RecipientType


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 3
- **Required**: true
### Comment


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 4
- **Required**: true
### StudentNumber


- **Type**: Int32
- **DefaultValue**: -1
- **ParameterValue**: Int32
- **PipelineInput**: false
- **Position**: 5
- **Required**: false
### StudentID


- **Type**: Int32
- **DefaultValue**: -1
- **ParameterValue**: Int32
- **PipelineInput**: false
- **Position**: 6
- **Required**: false
### OtherID


- **Type**: String
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 7
- **Required**: false
### PageID


- **Type**: String
- **DefaultValue**: 0
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 8
- **Required**: false
### AlertType


- **Type**: String
- **DefaultValue**: Alert
- **ParameterValue**: String
- **PipelineInput**: false
- **Position**: 9
- **Required**: false
## Examples 


###  Example 1 
```PowerShell
Send-AeriesAlert -SchoolCode 994 -RecipientID 1 -RecipientType "User" -Comment "This is an amazing Alert!"
```

This will send an Alert to the User with UID 1 to Aeries











## [Test-AeriesApiConnection]
## Synopsis
Test the connection for Aeries API calls 

## Syntax
```PowerShell
Test-AeriesApiConnection [<CommonParameters>]
```
## Description
The Test-AeriesApiConnection cmdlet is used to test the Aeries API connection

## Examples 


###  Example 1 
```PowerShell
Test-AeriesApiConnection
```

This will perform a web request against the configured Aeries Instance
