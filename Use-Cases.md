**Task Basics**
* [US 01.01.01](#01.01.01)
* [US 01.01.02](#01.01.02)
* [US 01.01.03](#01.01.03)
* [US 01.02.01](#01.02.01)
* [US 01.03.01](#01.03.01)
* [US 01.04.01](#01.04.01)
* [US 01.05.01](#01.05.01)

***

<table name="01.01.01">
<thead>
<tr>
<th>TYPE</th>
<th>DESCRIPTION</th>
</tr>
</thead>
<tbody>
<tr>
<td>ID</td>
<td>01.01.01</td>
</tr>
<tr>
<td>Name</td>
<td>Create a Problem</td>
</tr>
<tr>
<td>Actors</td>
<td>Patient</td>
</tr>
<tr>
<td>Goal</td>
<td>As a patient I want to record my problems, each denoted with a title, date started, a brief description. (Optional information can be: photo(s) and geo-location)</td>
</tr>
<tr>
<td>Trigger</td>
<td>Patient clicks “Record Problem” (button).</td>
</tr>
<tr>
<td>Precondition</td>
<td>Patient is registered with a care provider and has a problem</td>
</tr>
<tr>
<td>Postcondition</td>
<td>A problem is created with status of "Issue"</td>
</tr>
<tr>
<td>Basic Flow</td>
<td><ol>
<li>App provides form for patient to enter “Title”, “Date Started”, “Description” and UI to add a photo(s)/location</li> 
<li>While patient fills in information, form validates information by cases 01.01.02, 01.01.03</li>
<li>Once form is valid, patient clicks submit button. Patient is redirected to the new problem page</li>
</ol></td>
</tr>
<tr>
<td>Alternative Flow</td>
<td><ol>
<li>App provides simpler form that uses Android native camera to take a photo</li>
<li>Once a photo is taken, App asks if the photo is ok to submit
<ul><li>If yes, goto step 3</li><li> If no, goto step 1</li></ul>
</li>
<li>Patient is redirected to the new problem page with the title formatted as "<i>PatientName CurrentTime</i>"</li>
</ol></td>
</tr>
<tr>
<td>Exception Flow</td>
<td>
<ol>
<li>Invalid Form Exception: Patient is asked to fill out required fields</li>
<li>Camera Permission Exception: Patient is denied Alternative Flow and asked to enable camera permissions</li>
</ol></td>
</tr>
<tr>
<td>Includes</td>
<td>
<a href="#01.01.02">01.01.02</a> and <a href="#01.01.03">01.01.03</a>
</td>
</tr>
</tbody>
</table>

<table name="01.01.02">
<thead>
<tr>
<th>TYPE</th>
<th>DESCRIPTION</th>
</tr>
</thead>
<tbody>
<tr>
<td>ID</td>
<td>01.01.02</td>
</tr>
<tr>
<td>Name</td>
<td>Problem Title Validation</td>
</tr>
<tr>
<td>Actors</td>
<td>Patient</td>
</tr>
<tr>
<td>Goal</td>
<td>As a patient, I want the maximum length of the task title to be at least 30 characters.</td>
</tr>
<tr>
<td>Trigger</td>
<td>When patient presses a key</td>
</tr>
<tr>
<td>Precondition</td>
<td>The title field is focused and key pressed</td>
</tr>
<tr>
<td>Postcondition</td>
<td>Stops all keyboard input after 30 characters</td>
</tr>
<tr>
<td>Basic Flow</td>
<td><ol>
<li>Patient focueses on title field</li> 
<li>Patient enters keyboard input</li>
<li>Title validation function is called and checks if title length <= 30</li>
</ol></td>
</tr>
<tr>
<td>Alternative Flow</td>
<td></td>
</tr>
<tr>
<td>Exception Flow</td>
<td>
Invalid Title Exception: App does not handle anymore keypresses until title length <= 29</td>
</tr>
<tr>
<td>Includes</td>
<td>
<a href="#01.01.01">01.01.01</a>
</td>
</tr>
</tbody>
</table>

<table name="01.01.03">
<thead>
<tr><th>TYPE</th><th>DESCRIPTION</th></tr>
</thead>
<tbody>
<tr><td>ID</td><td>01.01.03</td></tr>
<tr>
<td>Name</td>
<td>Problem Description Validation</td>
</tr>
<tr>
<td>Actors</td>
<td>Patient</td>
</tr>
<tr>
<td>Goal</td>
<td>As a patient, I want the maximum length of the task description to be at least 300 characters</td>
</tr>
<tr>
<td>Trigger</td>
<td>When the patient enters a keyboard input</td>
</tr>
<tr>
<td>Precondition</td>
<td>The description field is focused and key pressed </td>
</tr>
<tr>
<td>Postcondition</td>
<td>The description field stops all text input after 300 characters</td>
</tr>
<tr>
<td>Basic Flow</td>
<td><ol>
<li>Patient focuses description field for their problem</li> 
<li>Patient enters keyboard input into field</li>
<li>Description validation function is called and checks if the text within the field is <= 300</li>
</ol></td>
</tr>
<tr>
<td>Alternative Flow</td>
<td></td>
</tr>
<tr>
<td>Exception Flow</td>
<td>
Invalid Description Exception: App does not handle anymore keypresses until title length <= 299</td>
</tr>
<tr>
<td>Includes</td>
<td>
<a href="#01.01.01">01.01.01</a>
</td>
</tr>
</tbody>
</table>

<table name="01.02.01">
<thead>
<tr><th>TYPE</th><th>DESCRIPTION</th></tr>
</thead>
<tbody>
<tr><td>ID</td><td>01.02.01</td></tr>
<tr>
<td>Name</td>
<td>Problems List</td>
</tr>
<tr>
<td>Actors</td>
<td>Patient, Care Provider</td>
</tr>
<tr>
<td>Goal</td>
<td>As a patient, I want to keep track of my problems. As a Care provider, I would like to see the problems of all my patients.</td>
</tr>
<tr>
<td>Trigger</td>
<td>When an actor clicks on "View problems" button</td>
</tr>
<tr>
<td>Precondition</td>
<td>The "View Problem" button is clicked</td>
</tr>
<tr>
<td>Postcondition</td>
<td>Actor is given a View of Problem Lists</td>
</tr>
<tr>
<td>Basic Flow</td>
<td><ol>
<li>Actor clicks on "View Problem" button</li> 
<li>App starts new Problem List Activity</li>
<li>App attaches problems to Problem List Activity and presents it</li>
</ol></td>
</tr>
<tr>
<td>Alternative Flow</td>
<td></td>
</tr>
<tr>
<td>Exception Flow</td>
<td>
Connection Failed Exception: Unable to retrieve problems from database, so load nothing</td>
</tr>
<tr>
<td>Includes</td>
<td>
<a href="#01.03.01">01.03.01</a> and <a href="#01.04.01">01.04.01</a>
</td>
</tr>
</tbody>
</table>

<table name="01.03.01">
<thead>
<tr><th>TYPE</th><th>DESCRIPTION</th></tr>
</thead>
<tbody>
<tr><td>ID</td><td>01.03.01</td></tr>
<tr>
<td>Name</td>
<td>Edit Problems</td>
</tr>
<tr>
<td>Actors</td>
<td>Patient</td>
</tr>
<tr>
<td>Goal</td>
<td>As a patient, I want to update my problems</td>
</tr>
<tr>
<td>Trigger</td>
<td>When an patient clicks on "Edit problems" button</td>
</tr>
<tr>
<td>Precondition</td>
<td>The "Edit Problem" button is clicked</td>
</tr>
<tr>
<td>Postcondition</td>
<td>Patient updates database with new problem information</td>
</tr>
<tr>
<td>Basic Flow</td>
<td><ol>
<li>Patient clicks on "Edit Problem" button</li> 
<li>App displays form for Patient to edit</li>
<li>Patient clicks "Save Edit" button and updates database and list</li>
</ol></td>
</tr>
<tr>
<td>Alternative Flow</td>
<td></td>
</tr>
<tr>
<td>Exception Flow</td>
<td>
Connection Failed Exception: Unable to connect to database, do nothing</td>
</tr>
<tr>
<td>Includes</td>
<td>
<a href="#01.02.01">01.02.01</a>
</td>
</tr>
</tbody>
</table>

<table name="01.04.01">
<thead>
<tr><th>TYPE</th><th>DESCRIPTION</th></tr>
</thead>
<tbody>
<tr><td>ID</td><td>01.04.01</td></tr>
<tr>
<td>Name</td>
<td>Delete Problem</td>
</tr>
<tr>
<td>Actors</td>
<td>Patient</td>
</tr>
<tr>
<td>Goal</td>
<td>As a patient, I want to delete my problems.</td>
</tr>
<tr>
<td>Trigger</td>
<td>When an actor clicks on "Delete Problems" button</td>
</tr>
<tr>
<td>Precondition</td>
<td>The "Delete Problem" button is clicked</td>
</tr>
<tr>
<td>Postcondition</td>
<td>Problem is deleted from list and updates database</td>
</tr>
<tr>
<td>Basic Flow</td>
<td><ol>
<li>Actor clicks on "Delete Problem" button</li> 
<li>App sends information to database and updates list by calling database</li>
</ol></td>
</tr>
<tr>
<td>Alternative Flow</td>
<td></td>
</tr>
<tr>
<td>Exception Flow</td>
<td>
Connection Failed Exception: Unable to connect to database, so do nothing until connection is established</td>
</tr>
<tr>
<td>Includes</td>
<td>
<a href="#01.02.01">01.02.01</a>
</td>
</tr>
</tbody>
</table>

<table name="01.05.01">
<thead>
<tr><th>TYPE</th><th>DESCRIPTION</th></tr>
</thead>
<tbody>
<tr><td>ID</td><td>01.05.01</td></tr>
<tr>
<td>Name</td>
<td>Add Records to Problem</td>
</tr>
<tr>
<td>Actors</td>
<td>Patient</td>
</tr>
<tr>
<td>Goal</td>
<td>As a patient I want to add records (photos, locations, comments) to problems.</td>
</tr>
<tr>
<td>Trigger</td>
<td>When an actor clicks on "Add Record" button</td>
</tr>
<tr>
<td>Precondition</td>
<td>Problem to be associated with record exists.</td>
</tr>
<tr>
<td>Postcondition</td>
<td>Record is added to list of records associated with problem.</td>
</tr>
<tr>
<td>Basic Flow</td>
<td><ol>
<li>Actor clicks on "Add Record" button</li> 
<li>Form to add record opens, with ability to set title, description, photos, and geo-location</li>
<li>Actor enters information; title and description are validated using <a href="#01.01.02">01.01.02</a> and <a href="#01.01.03">01.01.03</a>, respectively
<li>Actor clicks save button</li>
<li>App uses data to create Record and add it to Problem's Record list</li>
<li>Actor is returned to Problem page</li>
</ol></td>
</tr>
<tr>
<td>Alternative Flow</td>
<td></td>
</tr>
<tr>
<td>Exception Flow</td>
<td></td>
</tr>
<tr>
<td>Includes</td>
<td>
<a href="#01.01.02">01.01.02</a>, <a href="#01.01.03">01.01.03</a>
</td>
</tr>
</tbody>
</table>

<table name="02.01.01">
<thead>
<tr><th>TYPE</th><th>DESCRIPTION</th></tr>
</thead>
<tbody>
<tr><td>ID</td><td>02.0.1.01</td></tr>
<tr>
<td>Name</td>
<td>View all Records Associated with Problem</td>
</tr>
<tr>
<td>Actors</td>
<td>Patient, Care Provider</td>
</tr>
<tr>
<td>Goal</td>
<td>As a patient or care provider, I want to view all the records for a given problem, including its title, description, photo, etc.</td>
</tr>
<tr>
<td>Trigger</td>
<td>TODO</td>
</tr>
<tr>
<td>Precondition</td>
<td>TODO</td>
</tr>
<tr>
<td>Postcondition</td>
<td>TODO</td>
</tr>
<tr>
<td>Basic Flow</td>
<td>
TODO
</td>
</tr>
<tr>
<td>Alternative Flow</td>
<td></td>
</tr>
<tr>
<td>Exception Flow</td>
<td></td>
</tr>
<tr>
<td>Includes</td>
<td>
TODO
</td>
</tr>
</tbody>
</table>

| **TYPE** | **DESCRIPTION** |
|--|--|
|--|--|
|--|--|
|--|--|
|--|--|
|--|--|