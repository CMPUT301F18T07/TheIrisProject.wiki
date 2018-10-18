**Task Basics**
* [US 01.01.01](#01.01.01)
* [US 01.01.02](#01.01.02)
* [US 01.01.03](#01.01.03)
* [US 01.02.01](#01.02.01)
* [US 01.03.01](#01.03.01)
* [US 01.04.01](#01.04.01)
* [US 01.05.01](#01.05.01)

***

<a name="01.01.01"></a>

|TYPE|DESCRIPTION|
|--- |--- |
|ID|01.01.01|
|Name|Create a Problem|
|Actors|Patient|
|Goal|As a patient I want to record my problems, each denoted with a title, date started, a brief description. (Optional information can be: photo(s) and geo-location)|
|Trigger|Patient clicks “Record Problem” (button).|
|Precondition|Patient is registered with a care provider and has a problem|
|Postcondition|A problem is created with status of "Issue"|
|Basic Flow|<ol><li>App provides form for patient to enter “Title”, “Date Started”, “Description” and UI to add a photo(s)/location</li><li>While patient fills in information, form validates information by cases [01.01.02](01.01.02), [01.01.03](01.01.03)</li><li>Once form is valid, patient clicks submit button. Patient is redirected to the new problem page</li></ol>|
|Alternative Flow|<ol><li>App provides simpler form that uses Android native camera to take a photo</li><li>Once a photo is taken, App asks if the photo is ok to submit<ul><li>If yes, goto step 3</li><li>If no, goto step 1</li></ul></li><li>Patient is redirected to the new problem page with the title formatted as "PatientName CurrentTime"</li></ol>|
|Exception Flow|<ul><li>Invalid Form Exception: Patient is asked to fill out required fields</li><li>Camera Permission Exception: Patient is denied Alternative Flow and asked to enable camera permissions</li></ul>|
|Includes|[01.01.02](#01.01.02) and [01.01.03](#01.01.03)|

<a name="01.01.02"></a>

|TYPE|DESCRIPTION|
|--- |--- |
|ID|01.01.02|
|Name|Problem Title Validation|
|Actors|Patient|
|Goal|As a patient, I want the maximum length of the task title to be at least 30 characters.|
|Trigger|When patient presses a key|
|Precondition|The title field is focused and key pressed|
|Postcondition|Stops all keyboard input after 30 characters|
|Basic Flow|<ol><li>Patient focueses on title field</li><li>Patient enters keyboard input</li><li>Title validation function is called and checks if title length <= 30</li></ol>|
|Alternative Flow||
|Exception Flow|Invalid Title Exception: App does not handle anymore keypresses until title length <= 29|
|Includes|[01.01.01](#01.01.01)|

<a name="01.01.03"></a>

|TYPE|DESCRIPTION|
|--- |--- |
|ID|01.01.03|
|Name|Problem Description Validation|
|Actors|Patient|
|Goal|As a patient, I want the maximum length of the task description to be at least 300 characters|
|Trigger|When the patient enters a keyboard input|
|Precondition|The description field is focused and key pressed|
|Postcondition|The description field stops all text input after 300 characters|
|Basic Flow|<ol><li>Patient focuses description field for their problem</li><li>Patient enters keyboard input into field</li><li>Description validation function is called and checks if the text within the field is <= 300|
|Alternative Flow||
|Exception Flow|Invalid Description Exception: App does not handle anymore keypresses until title length <= 299|
|Includes|[01.01.01](#01.01.01)|

<a name="01.02.01"></a>

|TYPE|DESCRIPTION|
|--- |--- |
|ID|01.02.01|
|Name|Problems List|
|Actors|Patient, Care Provider|
|Goal|As a patient, I want to keep track of my problems. As a Care provider, I would like to see the problems of all my patients.|
|Trigger|When an actor clicks on "View problems" button|
|Precondition|The "View Problem" button is clicked|
|Postcondition|Actor is given a View of Problem Lists|
|Basic Flow|<ol><li>Actor clicks on "View Problem" button</li><li>App starts new Problem List Activity</li><li>App attaches problems to Problem List Activity and presents it|
|Alternative Flow||
|Exception Flow|Connection Failed Exception: Unable to retrieve problems from database, so load nothing|
|Includes|[01.03.01](#01.03.01) and [01.04.01](#01.04.01)|

<a name="01.03.01"></a>

|TYPE|DESCRIPTION|
|--- |--- |
|ID|01.03.01|
|Name|Edit Problems|
|Actors|Patient|
|Goal|As a patient, I want to update my problems|
|Trigger|When an patient clicks on "Edit problems" button|
|Precondition|The "Edit Problem" button is clicked|
|Postcondition|Patient updates database with new problem information|
|Basic Flow|<ol><li>Patient clicks on "Edit Problem" button</li><li>App displays form for Patient to edit</li><li>Patient clicks "Save Edit" button and updates database and list|
|Alternative Flow||
|Exception Flow|Connection Failed Exception: Unable to connect to database, do nothing|
|Includes|[01.02.01](#01.02.01)|

<a name="01.04.01"></a>

| **TYPE** | **DESCRIPTION** |
| --- | --- |
| ID | 01.04.01 |
| Name | Delete Problem |
| Actors | Patient |
| Goal | As a patient, I want to delete my problems. |
| Trigger | When an actor clicks on "Delete Problems" button |
| Precondition | The "Delete Problem" button is clicked |
| Postcondition | Problem is deleted from list and updates database |
| Basic Flow | <ol><li>Actor clicks on "Delete Problem" button</li><li>App sends information to database and updates list by calling database</li></ol> |
| Alternative Flow | |
| Exception Flow | Connection Failed Exception: Unable to connect to database, so do nothing until connection is established
| Includes | [01.02.01](#01.02.01) |

<a name="01.05.01"></a>

|TYPE|DESCRIPTION|
|--- |--- |
|ID|01.05.01|
|Name|Add Records to Problem|
|Actors|Patient|
|Goal|As a patient I want to add records (photos, locations, comments) to problems.|
|Trigger|When an actor clicks on "Add Record" button|
|Precondition|Problem to be associated with record exists.|
|Postcondition|Record is added to list of records associated with problem.|
|Basic Flow| <ol><li>Actor clicks on "Add Record" button</li><li>Form to add record opens, with ability to set title, description, photos, and geo-location</li><li>Actor enters information; title and description are validated using [01.01.02](#01.01.02) and [01.01.03](#01.01.03), respectively</li><li>Actor clicks save button</li><li>App uses data to create Record and add it to Problem's Record list</li><li>Actor is returned to Problem page</li></ol>|
|Alternative Flow||
|Exception Flow||
|Includes|[01.01.02](#01.01.02), [01.01.03](#01.01.03)|

<a name="02.01.01"></a>

|TYPE|DESCRIPTION|
|--- |--- |
|ID|02.0.1.01|
|Name|View all Records Associated with Problem|
|Actors|Patient, Care Provider|
|Goal|As a patient or care provider, I want to view all the records for a given problem, including its title, description, photo, etc.|
|Trigger|TODO|
|Precondition|TODO|
|Postcondition|TODO|
|Basic Flow|TODO|
|Alternative Flow||
|Exception Flow||
|Includes|TODO hi|