**Task Basics**
* [01.01](#01.01): Create a Problem
* [01.02](#01.02): View All Problems
* [01.03](#01.03): Edit Problem
* [01.04](#01.04): Delete Problem
* [02.01](#02.01): View Records Associated with Problem
* [02.02](#02.02): Add Record to Problem

***

<a name="01.01"></a>

|TYPE|DESCRIPTION|
|--- |--- |
|ID|01.01|
|Name|Create a Problem|
|Actors|Patient|
|Goal|As a patient I want to record my problems, each denoted with a title, date started, a brief description. (Optional information can be: photo(s) and geo-location)|
|Trigger|Patient clicks “Record Problem” (button).|
|Precondition|Patient is registered with a care provider and has a problem|
|Postcondition|A problem is created with status of "Issue"|
|Basic Flow|<ol><li>App provides form for patient to enter “Title”, “Date Started”, “Description” and UI to add a photo(s)/location</li><li>Once form is valid, patient clicks submit button. Patient is redirected to the new problem page</li></ol>|
|Exception Flow|Invalid Form Exception: Patient is asked to fill out required fields|
|Qualities|System responds within 1 second|
|Constraints|Title must be max 30 characters, description max 300 characters. Limits enforced while entering data into form.|

<a name="01.02"></a>

|TYPE|DESCRIPTION|
|--- |--- |
|ID|01.02|
|Name|View All Problems|
|Actors|Patient, Care Provider|
|Goal|As a patient, I want to keep track of my problems. As a Care provider, I would like to see the problems of all my patients.|
|Trigger|When an actor clicks on "View problems" button|
|Precondition|The "View Problem" button is clicked|
|Postcondition|Actor is given a View of Problem Lists|
|Basic Flow|<ol><li>Actor clicks on "View Problem" button</li><li>App starts new Problem List Activity</li><li>App attaches problems to Problem List Activity and presents it|
|Notes|Possibly add support for pagination of problems|

<a name="01.03"></a>

|TYPE|DESCRIPTION|
|--- |--- |
|ID|01.03|
|Name|Edit Problems|
|Actors|Patient|
|Goal|As a patient, I want to update my problems|
|Trigger|When an patient clicks on "Edit problems" button|
|Precondition|The "Edit Problem" button is clicked|
|Postcondition|Patient updates local database with new problem information|
|Basic Flow|<ol><li>Patient clicks on "Edit Problem" button</li><li>App displays form for Patient to edit</li><li>Patient clicks "Save Edit" button and updates local database and list|
|Related Artifacts|[01.02](#01.02)|
|Qualities|System responds within 1 second|
|Constraints|Title must be max 30 characters, description max 300 characters. Limits enforced while entering data into form.|

<a name="01.04"></a>

| **TYPE** | **DESCRIPTION** |
| --- | --- |
| ID | 01.04 |
| Name | Delete Problem |
| Actors | Patient |
| Goal | As a patient, I want to delete my problems. |
| Trigger | When an actor clicks on "Delete Problems" button |
| Precondition | The "Delete Problem" button is clicked |
| Postcondition | Problem is deleted from list and updates database |
| Basic Flow | <ol><li>Actor clicks on "Delete Problem" button</li><li>App sends information to local database and updates list by calling local database</li></ol> |
| Related Artifacts | [01.02](#01.02) |
| Qualities | System responds within 1 second |

<a name="02.01"></a>

|TYPE|DESCRIPTION|
|--- |--- |
|ID|02.01|
|Name|View All Records Associated with Problem|
|Actors|Patient, Care Provider|
|Goal|As a patient or care provider, I want to view all the records for a given problem, including its title, description, photo, etc.|
|Trigger|When the actor clicks on a Problem in Problems list|
|Precondition|Actor wants to view records|
|Postcondition|List of all Records for selected Problem is displayed|
|Basic Flow|<ol><li>New view pops up</li><li>System populates view with Records</li></ol>|
|Related Artifacts|[02.02](#02.02)|

<a name="02.02"></a>

|TYPE|DESCRIPTION|
|--- |--- |
|ID|02.02|
|Name|Add Record to Problem|
|Actors|Patient|
|Goal|As a patient I want to add records (photos, locations, comments) to problems. As a patient, I want the maximum number of photographs that can be attached to a record to be at least 10.|
|Trigger|When an actor clicks on "Add Record" button|
|Precondition|Problem to be associated with record exists.|
|Postcondition|Record is added to list of records associated with problem.|
|Basic Flow| <ol><li>Actor clicks on "Add Record" button</li><li>Form to add record opens, with ability to set title, description, photos, body location, and geo-location</li><li>Actor enters title and description</li><li>Actor toggles geo-location on/off</li><li>Actor optionally adds body locations and photos by click "add" buttons</li><li>Actor clicks save button</li><li>App uses data to create Record and add it to Problem's Record list</li><li>Actor is returned to Problem page</li></ol>|
|Exception Flow|If geo-location is toggled on and location permissions not granted, system asks for grant.|
|Includes|[02.03](#02.03), [02.04](#02.04), [02.05](#02.05)|
|Related Artifacts|[02.01](#02.01)|
|Qualities|System responds within 1 second|
|Constraints|Title must be max 30 characters, description max 300 characters. Limits enforced while entering data into form.|

<a name="02.03"></a>

|TYPE|DESCRIPTION|
|--- |--- |
|ID|02.03|
|Name|Add Photo to Record|
|Actors|Patient|
|Goal|As a patient, records can have a photo. As a patient, I want some method of helping me take consistent photos, so that when I show the doctor any progression such as the growth of a mole is evident. 
As a sys admin, I want each photograph to be under 65536 bytes in size.|
|Trigger|Actor clicks "take photo" button on Records form|
|Precondition|Record is being created|
|Postcondition|Record has associated photos; Record form shows new taken photo|
|Basic Flow|<ol><li>System opens up camera with overlay of old photo, if its exists</li><li>User takes photo</li><li>System compresses photo if it is larger than 65536 bytes</li><li></li><li>System returns actor to Record form</li></ol>|
|Exception Flow|If app does not have camera permissions, ask for access. If denied, return to Record form.|
|Extends|[02.02](#02.02)|