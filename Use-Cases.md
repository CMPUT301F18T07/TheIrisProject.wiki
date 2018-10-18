

**Problems**
* [01.01](#01.01): Create a Problem
* [01.02](#01.02): View All Problems
* [01.03](#01.03): View Problem
* [01.04](#01.04): Edit Problem
* [01.05](#01.05): Delete Problem
* [01.06](#01.06): Slideshow Mode
 
**Records**
* [02.01](#02.01): Add Record to Problem
* [02.02](#02.02): Add Photo to Record
* [02.03](#02.03): Add Body Location to Record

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
|Name|View Problem|
|Actors|Patient, Care Provider|
|Goal|As a patient or care provider, I want to view all the records for a given problem, including its title, description, photo, etc.|
|Trigger|When the actor clicks on a Problem in Problems list|
|Precondition|Actor wants to view records|
|Postcondition|List of all Records for selected Problem is displayed|
|Basic Flow|<ol><li>New view pops up</li><li>System populates view with Records</li></ol>|
|Related Artifacts|[02.01](#02.01)|

<a name="01.04"></a>

|TYPE|DESCRIPTION|
|--- |--- |
|ID|01.04|
|Name|Edit Problem|
|Actors|Patient|
|Goal|As a patient, I want to update my problems|
|Trigger|When an patient clicks on "Edit problem" button|
|Precondition|The "Edit Problem" button is clicked|
|Postcondition|Patient updates local database with new problem information|
|Basic Flow|<ol><li>Patient clicks on "Edit Problem" button</li><li>App displays form for Patient to edit</li><li>Patient clicks "Save Edit" button and updates local database and list|
|Related Artifacts|[01.03](#01.03)|
|Qualities|System responds within 1 second|
|Constraints|Title must be max 30 characters, description max 300 characters. Limits enforced while entering data into form.|

<a name="01.05"></a>

| TYPE | DESCRIPTION |
| --- | --- |
| ID | 01.05 |
| Name | Delete Problem |
| Actors | Patient |
| Goal | As a patient, I want to delete my problems. |
| Trigger | When an actor clicks on "Delete Problems" button |
| Precondition | The "Delete Problem" button is clicked |
| Postcondition | Problem is deleted from list and updates database |
| Basic Flow | <ol><li>Actor clicks on "Delete Problem" button</li><li>App sends information to local database and updates list by calling local database</li></ol> |
| Related Artifacts | [01.02](#01.02) |
| Qualities | System responds within 1 second |

<a name="01.06"></a>

|TYPE|DESCRIPTION|
|--- |--- |
|ID|01.06|
|Name|Slideshow Mode|
|Actors|Patient|
|Goal|As a patient, I need to have a slideshow mode whereby photo records of a problem can be browsed by clicking. So I could "animate” changes to a doctor.|
|Trigger|When actor clicks "show slideshow" button on Problem view|
|Precondition|Actor wants to see slideshow of all photos associated with Problem|
|Postcondition|System shows a view that lets actor animate photos over time|
|Basic Flow|<ol><li>System gets all photos associated with Problem</li><li>System displays earliest photo and previous/next/exit buttons</li><li>Actor presses "next" button</li><li>System hides current photo and displays chronologically-next photo</li><li>Goto 3 until all photos exhausted</li><li>Actor clicks exit button</li><li>System returns actor to Problem view</li></ol>|
|Alternate Flow 1|If system displays earliest photo and user clicks "previous" buttton:<br /><ul><li>System does nothing</li></ul>|
|Alternate Flow 2|If system displays earliest photo and user clicks "next" buttton *n* times:<br /><ul><li>System hides current photo and displays chronologically-previous photo</li></ul>|
|Related Artifacts|[02.01](#02.01)|

<a name="02.01"></a>

|TYPE|DESCRIPTION|
|--- |--- |
|ID|02.01|
|Name|Add Record to Problem|
|Actors|Patient|
|Goal|As a patient I want to add records (photos, locations, comments) to problems. As a patient, I want the maximum number of photographs that can be attached to a record to be at least 10.|
|Trigger|When an actor clicks on "Add Record" button|
|Precondition|Problem to be associated with record exists.|
|Postcondition|Record is added to list of records associated with problem.|
|Basic Flow| <ol><li>Actor clicks on "Add Record" button</li><li>Form to add record opens, with ability to set title, description, photos, body location, and geo-location</li><li>Actor enters title and description</li><li>Actor toggles geo-location on/off</li><li>Actor optionally adds body locations and photos by click "add" buttons</li><li>Actor clicks save button</li><li>App uses data (and a generated timestamp) to create Record and add it to Problem's Record list</li><li>Actor is returned to Problem page</li></ol>|
|Exception Flow|If geo-location is toggled on and location permissions not granted, system asks for grant.|
|Includes|[02.02](#02.02), [02.03](#02.03)|
|Related Artifacts|[01.03](#01.03)|
|Qualities|System responds within 1 second|
|Constraints|Title must be max 30 characters, description max 300 characters. Limits enforced while entering data into form.|

<a name="02.02"></a>

|TYPE|DESCRIPTION|
|--- |--- |
|ID|02.02|
|Name|Add Photo to Record|
|Actors|Patient|
|Goal|As a patient, records can have a photo. As a patient, I want some method of helping me take consistent photos, so that when I show the doctor any progression such as the growth of a mole is evident. As a sys admin, I want each photograph to be under 65536 bytes in size.|
|Trigger|Actor clicks "take photo" button on Records form|
|Precondition|Record is being created|
|Postcondition|Record has associated photos; Record form shows new taken photo|
|Basic Flow|<ol><li>System opens up camera with overlay of old photo, if its exists</li><li>User takes photo</li><li>System compresses photo if it is larger than 65536 bytes (256x256)</li><li>System returns actor to Record form</li></ol>|
|Exception Flow|If app does not have camera permissions, ask for access. If denied, return to Record form.|
|Extends|[02.01](#02.01)|
|Open Issues|Figure out purpose of having 10 photos for the same record (i.e. same timestamp, same angle/orientation).|

<a name="02.03"></a>

|TYPE|DESCRIPTION|
|--- |--- |
|ID|02.03|
|Name|Add Body Locations to Record|
|Actors|Patient|
|Goal|As a patient, records can have a body location.|
|Trigger|Actor clicks the "add body locations" button on Records form|
|Precondition|Record is being created|
|Postcondition|Record has associated body locations; Record form shows image of body location to indicate it has been set|
|Basic Flow||
|Exception Flow||
|Extends|[02.01](#02.01)|
|Open Issues|Figure out relationship between photos, body locations photos, and body location / doll cutout|
