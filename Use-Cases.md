

**Problems**
* [01.01](#01.01): Create a Problem
* [01.02](#01.02): View All Problems
* [01.03](#01.03): View Problem
* [01.04](#01.04): Edit Problem
* [01.05](#01.05): Delete Problem
* [01.06](#01.06): Slideshow Mode
* [01.07](#01.07): View All Record Locations
 
**Records**
* [02.01](#02.01): Add Record to Problem
* [02.02](#02.02): Add Photo to Record
* [02.03](#02.03): Add Body Location to Record
* [02.04](#02.04): Remove Body Location Photo
* [02.05](#02.05): Add Geo-Location to Record
* [02.06](#02.06): View Record
* [02.07](#02.07): Edit Record

**User Profiles**
* [03.01](#03.01): Create User Profile
* [03.02](#03.02): Edit User Profile
* [03.03](#03.03): View User Profile Details
* [03.04](#03.04): Login to Profile
* [03.05](#03.05): Generate Transfer User Code

**Searching**
* [04.01](#04.01): Search for Problems or Records
* [04.02](#04.02): Searching for Problems/Records with Geolocation
* [04.03](#04.03): Searching for Problems/Records with Body Location

**Care Provider**
* [05.01](#05.01): List All Patients
* [05.02](#05.02): Add Patient
* [05.03](#05.03): Add Comment

**Wow Factors**
* [06.01](#06.01): Import Patients From Contacts List
* [06.02](#06.02): Logo Splash Page
***

<a name="01.01"></a>

|TYPE|DESCRIPTION|
|--- |--- |
|ID|01.01|
|Name|Create a Problem|
|Actors|Patient|
|Goal|Let the Patient create a Problem to record info and progress about one of their medical issues. Problems have a title, date started, and a brief description. (Optional information: Body Photo(s))|
|Trigger|Patient selects the “Record Problem” (button).|
|Precondition|Patient is registered with a care provider and has a problem|
|Postcondition|A problem is created with status of "Issue"|
|Basic Flow|<ol><li>System provides form via Create Problem View for Patient to enter title, start date, description, Body Photo(s)</li><li>Once form is valid, Patient selects the submit button. Patient is redirected to the new Problem View</li></ol>|
|Exception Flow|Invalid Form Exception: Patient is asked to fill out required fields|
|Qualities|System responds within 1 second. If User is offline, the new Problem will be synchronized with the online database when network connection has been re-established.|
|Constraints|Title must be max 30 characters, description max 300 characters. Limits enforced while entering data into form.|
|Related User Stories|01.01.01 to 01.01.03|

<a name="01.02"></a>

|TYPE|DESCRIPTION|
|--- |--- |
|ID|01.02|
|Name|View All Problems|
|Actors|Patient, Care Provider|
|Goal|Let the patient view all of their problems or care provider view all of their specified patient's problems|
|Trigger|If User is Patient:<ul><li>When User logs in</li></ul>If User is Care Provider:<ul><li>When User selects on Patient in Patients List View</li></ul>|
|Precondition|Patient whose Problems are being used exists|
|Postcondition|User is given Problem List View|
|Basic Flow|<ol><li>System starts new Problem List View</li><li>System attaches problems to Problem List View and presents it|
|Notes|Possibly add support for pagination of Problems|
|Related User Stories|01.02.01, 07.01.02|

<a name="01.03"></a>

|TYPE|DESCRIPTION|
|--- |--- |
|ID|01.03|
|Name|View Problem|
|Actors|Patient, Care Provider|
|Goal|Let the Patient view all of the Records for one of their given Problems, or let the Care Provider view all Records for a problem of their specified Patient. Also show the Problem's title, description, Body Photos, etc, as well as any Care Provider comments|
|Trigger|When the User selects on a Problem in Problems List View|
|Precondition|User wants to view Records|
|Postcondition|Problem View for selected Problem is displayed|
|Basic Flow|<ol><li>Problem View pops up</li><li>System populates view with Records</li></ol>|
|Related Artifacts|[02.01](#02.01)|
|Related User Stories|02.01.01|

<a name="01.04"></a>

|TYPE|DESCRIPTION|
|--- |--- |
|ID|01.04|
|Name|Edit Problem|
|Actors|Patient|
|Goal|Let the patient update the information for their Problem|
|Trigger|When an Patient selects the "Edit problem" button on the Problem View|
|Precondition|The "Edit Problem" button is selected|
|Postcondition|Patient updates Local Database with new Problem information|
|Basic Flow|<ol><li>Patient selects the "Edit Problem" button</li><li>System displays Edit Problem View</li><li>Patient makes desired changes and selects the "Save Edit" button and updates Local Database and Problems List View|
|Related Artifacts|[01.03](#01.03)|
|Qualities|System responds within 1 second. If User is offline, the edited Problem will be synchronized with the online database when network connection has been re-established.|
|Constraints|Title must be max 30 characters, description max 300 characters. Limits enforced while entering data into form.|
|Related User Stories|01.03.01|

<a name="01.05"></a>

| TYPE | DESCRIPTION |
| --- | --- |
| ID | 01.05 |
| Name | Delete Problem |
| Actors | Patient |
| Goal | Let the patient delete one of their problems |
| Trigger | When an actor selects the "Delete Problem" button after long-holding on a Problem in the Problems List View |
| Precondition | The "Delete Problem" button is selected |
| Postcondition | Problem is deleted from list and updates Local Database |
| Basic Flow | <ol><li>User selects the "Delete Problem" button</li><li>System sends information to Local Database and updates list by calling Local Database, and updates Problems List View</li></ol> |
| Related Artifacts | [01.02](#01.02) |
| Qualities | System responds within 1 second. If User is offline, the deleted Problem will be synchronized with the online database when network connection has been re-established.|
|Related User Stories|01.04.01|

<a name="01.06"></a>

|TYPE|DESCRIPTION|
|--- |--- |
|ID|01.06|
|Name|Slideshow Mode|
|Actors|Patient|
|Goal| Let the user "animate" changes to a doctor through a slideshow mode that shows each photo associated with the problem upon interaction|
|Trigger|When actor selects the "show slideshow" button on Problem view|
|Precondition|User wants to see slideshow of all photos associated with Problem|
|Postcondition|System shows a view that lets actor animate photos over time|
|Basic Flow|<ol><li>System gets all photos associated with Problem</li><li>System displays earliest photo and previous/next/exit buttons</li><li>User presses "next" button</li><li>System hides current photo and displays chronologically-next photo</li><li>Goto 3 until all photos exhausted</li><li>User selects the exit button</li><li>System returns actor to Problem view</li></ol>|
|Alternate Flow 1|If system displays earliest photo and user selects the "previous" buttton:<br /><ul><li>System does nothing</li></ul>|
|Alternate Flow 2|If system displays earliest photo and user selects the "next" buttton *n* times, followed by the "previous" button once:<br /><ul><li>System hides current photo and displays chronologically-previous photo</li></ul>|
|Related Artifacts|[02.01](#02.01)|
|Related User Stories|02.10.01|

<a name="01.07"></a>

|TYPE|DESCRIPTION|
|--- |--- |
|ID|01.07|
|Name|View All Record Locations|
|Actors|Patient, Care Provider|
|Goal|Allow the User to see a map of all records for a patient that have locations|
|Trigger|User selects the "View record locations" button in Problems List View|
|Precondition|User is viewing all Problems|
|Postcondition|A map is shown containing locations of all Records for the given Patient|
|Basic Flow|<ol><li>User selects the "View all record locations" button<li>System displays map with all Record Locations for given Patient</li></ol>|
|Related User Stories|10.03.01|

<a name="02.01"></a>

|TYPE|DESCRIPTION|
|--- |--- |
|ID|02.01|
|Name|Add Record to Problem|
|Actors|Patient|
|Goal|Let the patient add records (photos, locations, comments) to Problems.|
|Trigger|When a patient selects the "Add Record" button|
|Precondition|Problem to be associated with record exists.|
|Postcondition|Record is added to list of records associated with Problem.|
|Basic Flow| <ol><li>User selects the "Add Record" button</li><li>Form to add record opens, with ability to set title, description, Record Photos, Body Location, and geo-location</li><li>User enters title and description</li><li>User optionally adds geo-location, Body Locations, and Record Photos by selecting the "add" buttons</li><li>User selects the save button</li><li>System uses data (and a generated timestamp) to create Record and add it to Problem's Record list</li><li>User is returned to Problem View</li></ol>|
|Includes|[02.02](#02.02), [02.03](#02.03)|
|Related Artifacts|[01.03](#01.03)|
|Qualities|System responds within 1 second. If User is offline, the new Record will be synchronized with the online database when network connection has been re-established.|
|Constraints|Title must be max 30 characters, description max 300 characters. Limits enforced while entering data into form.|
|Related User Stories|01.05.01, 02.02.01 to 02.06.01, 02.08.01, 09.01.01, 10.01.01|

<a name="02.02"></a>

|TYPE|DESCRIPTION|
|--- |--- |
|ID|02.02|
|Name|Add Photo to Record|
|Actors|Patient|
|Goal|Let the patient add a Record Photo of the medical issue at a certain point in time to the Record|
|Trigger|User selects the "take photo" button on Edit Record View|
|Precondition|Record is being created|
|Postcondition|Record has associated Record Photos; Edit Record View shows new taken Record Photo|
|Basic Flow|<ol><li>System opens up camera with overlay of old photo, if its exists</li><li>User takes photo</li><li>System compresses photo if it is larger than 65536 bytes (256x256)</li><li>System returns actor to Edit Record View</li></ol>|
|Exception Flow|<ul><li>If app does not have camera permissions, ask for access. If denied, return to Edit Record View.</li><li>If maximum photos for Record is reached, display warning to patient and don't add photo</li></ul>|
|Extends|[02.01](#02.01)|
|Related User Stories|02.06.01, 02.09.01, 09.01.01, 09.01.02, 09.03.01|

<a name="02.03"></a>

|TYPE|DESCRIPTION|
|--- |--- |
|ID|02.03|
|Name|Add Body Locations to Record|
|Actors|Patient|
|Goal|Let the patient add a Body Location for a given Record.|
|Trigger|User selects the "add body locations" button on Edit Record View|
|Precondition|Record is being created|
|Postcondition|Record has associated Body Locations; Record form shows image of Body Location on associated Body Photo to indicate it has been set|
|Basic Flow|<ol><li>User chooses Body Photo</li><li>System displays chosen photo and prompts User to choose specific location</li><li>User chooses location</li><li>System stores this as a Body Location for the Record</li></ol>|
|Exception Flow|1.1 User chooses invalid photo file<br/> 1.2 Reset photo selection and go back to 1|
|Qualities|Body-location photos are stored locally and remotely.|
|Extends|[02.01](#02.01)|
|Related User Stories|02.04.01, 11.07.01|

<a name="02.04"></a>

|TYPE|DESCRIPTION|
|--- |--- |
|ID|02.04|
|Name|Remove Body Location Photo|
|Actors|Patient|
|Goal|Let the patient remove a Body Location photo for a given Record.|
|Trigger|User selects the "x" button on the Body Location photo in the Edit Record View|
|Precondition|Body Location photo has been uploaded|
|Postcondition|Body Location photo removed from the associated record|
|Basic Flow|<ol><li>User has body location photo uploaded</li><li>System displays the uploaded body location photo in the edit record viewn</li><li>User selects the "x" button on the body location photo</li><li>System removes the body location photo</li></ol>|
|Extends|[02.01](#02.01)|
|Related User Stories|02.04.01, 11.01.01 to 11.06.01, 11.08.01, 11.09.01|

<a name="02.05"></a>

|TYPE|DESCRIPTION|
|--- |--- |
|ID|02.05|
|Name|Add Geo-Location to Record|
|Actors|Patient|
|Goal|Let the patient add a geo-location associated with a given Record|
|Trigger|User selects the “add geo-location” button on Edit Record View|
|Precondition|Record is being created|
|Postcondition|Record is associated with the given geo-location; The geo-location on a map is displayed to the user in the record form|
|Basic Flow|<ol><li>System displays map of their nearby area and prompts User to choose the geo-location</li><li>User specifies geo-location</li><li>System stores this as a geo-location for the record, and returns User to Edit Record View</li></ol>|
|Exception Flow|1.1 User has location services permission disabled<br/> 1.2 User is asked to allow app to use location services<br /> 1.3 Go back to 1 if User accepts, otherwise navigate back to Record View|
|Extends|[02.01](#02.01)|
|Related User Stories|10.01.01, 10.02.01|

<a name="02.06"></a>

|TYPE|DESCRIPTION|
|--- |--- |
|ID|02.06|
|Name|View Record|
|Actors|Patient, Care Provider|
|Goal|Allow User to view a given Record|
|Trigger|User selects a Record in Record List View|
|Precondition|User wants to view Record, and has permission to view this User's details|
|Postcondition|Record is viewed by User|
|Basic Flow|<ol><li>User selects Record</li><li>System opens up Record View, displaying geo-location on map, Record Photos, text details, etc</li></ol>|
|Related Artifacts|[01.03](#01.03), [02.07](#02.07)|
|Related User Stories|10.02.01|

<a name="02.07"></a>

|TYPE|DESCRIPTION|
|--- |--- |
|ID|02.07|
|Name|Edit Record|
|Actors|Patient|
|Goal|Allow User to edit Record|
|Trigger|User selects the "edit" button in Record View|
|Precondition|User wants to change Record, and Record belongs to user|
|Postcondition|System updates Record in Local Database|
|Basic Flow|<ol><li>User selects the "edit" button</li><li>System opens up Edit Record View, displaying form similar to Add Record View (except with existing details filled in)</li><li>User enters new details and hits "save" button</li><li>System takes details and applies them to Local Database, returning User to Record View</li></ol>|
|Qualities|System responds within 1 second. If User is offline, the edited Record will be synchronized with the online database when network connection has been re-established.|
|Exception Flow|If User attempts to edit geo-location while location permissions not granted, system asks for grant.|
|Constraints|Title must be max 30 characters, description max 300 characters. Limits enforced while entering data into form.|
|Related Artifacts|[02.06](#02.06)|
|Related User Stories|08.01.01|

<a name="03.01"></a>

|TYPE|DESCRIPTION|
|--- |--- |
|ID|03.01|
|Name|Create Profile|
|Actors|Patient, Care Provider|
|Goal|Let the User make a Profile to gain access to app's core functions|
|Trigger|User selects the "Create Profile" option|
|Precondition|User does not have a Profile|
|Postcondition|System creates Profile for User and user is logged in|
|Basic Flow|<ol><li>User selects the "Create Profile" option when app starts</li><li>System loads Create Profile View, which has form for User to fill out</li><li>User fills in username, phone number, email address, and type (Patient or Care Provider)</li><li>User submits form</li><li>System creates Profile and redirects User into the Problems List View (if User is Patient) or Patients List View (if User is Care Provider)</li></ol>|
|Exception Flow|4.1. Invalid Username<br/>&nbsp; 4.1.1 Notify User that username is invalid<br/>&nbsp; 4.1.2 Goto step 2<br/>4.2. Invalid Email<br/>&nbsp; 4.2.1 Notify User that email is invalid<br/>&nbsp; 4.2.2 Goto step 2<br/>4.3. Invalid Phone Number<br/>&nbsp; 4.3.1 Notify User that phone number is invalid<br/>&nbsp; 4.3.2 Goto step 2<br/>|
|Constraints|Username must not already be in use, &ge;8 and &le;20 characters and contain no special characters and cannot be empty</br>Password must be &ge;5 and &le;20 characters, must not contain spaces|
|Related User Stories|03.01.01 to 03.01.03, 03.04.01|

<a name="03.02"></a>

|TYPE|DESCRIPTION|
|--- |--- |
|ID|03.02|
|Name|Edit Profile|
|Actors|Patient|
|Goal|Allow user to update/change their User data|
|Trigger|User selects the "edit profile" option from the Problems List view|
|Precondition|User has a Profile and is already logged in|
|Postcondition|Account is updated with the new account information inputted by the user|
|Basic Flow|<ol><li>User selects the "Edit Profile" option on the Problems List view<li>System shows Edit Profile View with all fields filled with appropriate information<li>User edits and submits changes<li>System updates account information, and takes user back to Problems List view</li></li></ol>|
|Exception Flow|3.1 Incorrect Form Exception: User is asked to enter all fields required and all fields to have correct input|
|Related User Stories|03.02.01|

<a name="03.03"></a>

|TYPE|DESCRIPTION|
|--- |--- |
|ID|03.03|
|Name|View a Profile|
|Actors|Patient, Care Provider|
|Goal|To see another User's contact information|
|Trigger|Accessing User selects the "see contact info" button|
|Precondition|Accessing User wants to view contact info, and has permission to view Profile|
|Postcondition|A contact info page pertaining to the username selected on is displayed to the User|
|Basic Flow|<ol><li>User selects the "see contact info" button</li><li>System displays Profile View containing contact info the User that was selected on</li></ol>|
|Related User Stories|03.03.01|

<a name="03.04"></a>

|TYPE|DESCRIPTION|
|--- |--- |
|ID|03.04|
|Name|Login to Profile on New Device|
|Actors|Patient, Care Provider|
|Goal|Let the User login to their Profile|
|Trigger|User selects the "Login to Profile" option|
|Precondition|User has created a Profile|
|Postcondition|User successfully logs into the app with their Profile|
|Basic Flow|<ol><li>User selects the "Login to Profile" option when app starts</li><li>System displays Login View</li><li>User enters the generated code of their profile<li>System logs the User into the system</li></ol>|
|Exception Flow|3.1. Code not found<br/>&nbsp; 3.1.1 Notify User that there is no profile associated with the given code<br/>&nbsp; 3.1.2 Goto step 3<br/>|
|Qualities|System responds within 1 second. If User is offline, System will indicate that the no network connection is established and that the System cannot retrieve information from online database.|
|Related User Stories|03.05.01|

<a name="03.05"></a>

|TYPE|DESCRIPTION|
|--- |--- |
|ID|03.05|
|Name|Generate Transfer User Code|
|Actors|Patient, Care Provider|
|Goal|Generates a code that allows the user to enable a new device|
|Trigger|User selects the "Generate Transfer Code" button in view profile|
|Precondition|User has a registered profile|
|Postcondition|Code can be used to enable a new device|
|Basic Flow|<ol><li>User selects the "Generate Transfer Code" button in view profile</li><li>System generates the transfer code</li></ol>|
|Qualities|If the generated code is not used, the same code will appear the next time "Generate Transfer Code" is pressed. Else, a new code will be generated when "Generate Transfer Code" is pressed.|
|Related User Stories|03.06.01|

<a name="04.01"></a>

|TYPE|DESCRIPTION|
|--- |--- |
|ID|04.01|
|Name|Search for Problems or Records|
|Actors|Patient, Care Provider|
|Goal|Allow User to look up problem/record by keyword|
|Trigger|User selects the search button at the bottom of the screen|
|Precondition|User is already logged in|
|Postcondition|Problems/Records that correspond to the keywords will be displayed|
|Basic Flow|<ol><li>User selects the search button on Problems List View<li>System takes User to Search View</li><li>User enters in keywords pertaining to the search<li>System displays all of the Problems/Records that pertain to the search that the User has authorization to access</ol>|
|Qualities|System responds within 1 second. If User is offline, the System will indicate that there is no network connection established and that the System cannot retrieve queried information from online database.|
|Related User Stories|04.01.01|

<a name="04.02"></a>

|TYPE|DESCRIPTION|
|--- |--- |
|ID|04.02|
|Name|Searching for Problems/Records with Geo-location|
|Actors|Patient, Care Provider|
|Goal|Search for Problems/Records with specified keywords that are near the specified geo-location|
|Trigger|User selects the search button at the bottom of the screen|
|Precondition|User is already logged in|
|Postcondition|Problems/Records that correspond to the keywords and geo-location will be displayed|
|Basic Flow|<ol><li>User selects the search button on List all problems page<li>System takes User to Search View</li><li>User enters in keywords pertaining to the search including geo-location<li>System displays all Problems/Records that pertain to the search</ol>|
|Extends|4.01|
|Related User Stories|04.02.01|

<a name="04.03"></a>

|TYPE|DESCRIPTION|
|--- |--- |
|ID|04.03|
|Name|Searching for Problems/Records with Body Location|
|Actors|Patient, Care Provider|
|Goal|Search for problems/records with specified keywords that are associated with specified Body Location|
|Trigger|User selects the search button at the bottom of the screen|
|Precondition|User is already logged in|
|Postcondition|Problems/Records that correspond to the keywords and Body Location will be displayed|
|Basic Flow|<ol><li>User selects the search button on Problems List view<li>System takes User to Search  View</li><li>User enters in keywords pertaining to the search including Body Location<li>System displays all Problems/Records that pertain to the search</ol>|
|Exception Flow||
|Extends|4.01|
|Related User Stories|04.03.01|

<a name="05.01"></a>

|TYPE|DESCRIPTION|
|--- |--- |
|ID|05.01|
|Name|List All Patients|
|Actors|Care Provider|
|Goal|List all Patients that are assigned to the current Care Provider|
|Trigger|Care Provider logs in|
|Precondition|Care Provider has an Profile|
|Postcondition|All Patients that are assigned to the Care Provider are listed|
|Basic Flow|<ol><li>User has logs in<li>System displays all Patients that are assigned to the Care Provider (i.e. the Patients List View)</ol>|
|Related User Stories|06.01.01|

<a name="05.02"></a>

|TYPE|DESCRIPTION|
|--- |--- |
|ID|05.02|
|Name|Add Patient|
|Actors|Care Provider|
|Goal|Add new Patient to the list of Patients that are assigned to the Care Provider|
|Trigger|User selects the "Add Patient" button on the Patients List View|
|Precondition|Patient has a Profile|
|Postcondition|List of Patients that are assigned to the Care Provider has been updated with new Patient|
|Basic Flow|<ol><li>User selects the "Add Patient" button<li>System takes user to Add Patient View<li>User fills in appropriate information about Patient being added and submits form<li>System updates list of Patients that are assigned to the Care Provider, and returns User to Patients List View</li></li></ol>|
|Exception Flow|3.1 Incorrect Form Exception: User is asked to enter all fields required and all fields to have correct input|
|Qualities|System responds within 1 second. If User is offline, the new Patient will be synchronized with the online database when network connection has been re-established.|
|Related User Stories|07.01.01|

<a name="05.03"></a>

|TYPE|DESCRIPTION|
|--- |--- |
|ID|05.03|
|Name|Add Comment|
|Actors|Care Provider|
|Goal|Add a Comment in a Patient's Problem|
|Trigger|User selects the "Add Comment" button in Problem View|
|Precondition|User has selected a Patient and is currently viewing the Patient's Problem|
|Postcondition|Comment is associated with Problem|
|Basic Flow|<ol><li>User selects the "Add Comment Record" button in Problem View View<li>System takes user to "Add Comment" View<li>User fills in Comment field and submits form<li>System updates Problem</li></li></ol>|
|Exception Flow|3.1 Incorrect Form Exception: User is asked to enter all fields required and all fields to have correct input|
|Qualities|System responds within 1 second. If User is offline, the new Comment will be synchronized with the online database when network connection has been re-established.|
|Related User Stories|07.01.03|
|Issues|Might need restriction on comment length (not specified in project description)|

<a name="06.01"></a>

|TYPE|DESCRIPTION|
|--- |--- |
|ID|06.01|
|Name|Import Patients From Contacts List|
|Actors|User|
|Goal|Mass import patients from phone contacts list|
|Trigger|User clicks contact books button on add patient list
|Precondition|User is a Care Provider|
|Postcondition|User adds patients from their contacts list|
|Basic Flow|<ol><li>User clicks contact books on add patients page</li><li>User grants permission for app to access contacts</li><li>User checks contacts to add to their patients list</li><li>User clicks check mark to add patients</li><li>System updates database accordingly with patients and user</li></ol>|
|Exception Flow||
|Qualities|User should have no problem understanding the flow of the process to add from contact list|
|Related User Stories|07.01.03|

<a name="06.02"></a>

|TYPE|DESCRIPTION|
|--- |--- |
|ID|06.02|
|Name|Logo Splash Page|
|Actors|User|
|Goal|Display a splash art of app logo|
|Trigger|User starts app|
|Precondition|App is not running before User starts app|
|Postcondition|Splash animation is displayed to the User|
|Basic Flow|<ol><li>User selects the app icon in the home screen of the device.</li><li>System displays splash animation for 4 seconds</li><li>System brings User to Login View if already not logged in, or their landing page if they are</li></ol>|
|Qualities|System displays the splash animation for at least 4 seconds.|
|Related User Stories|03.04|