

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
* [02.04](#02.04): Add Geo-Location to Record
* [02.05](#02.05): View Record
* [02.06](#02.06): Edit Record

**User Profiles**
* [03.01](#03.01): Create User Profile
* [03.02](#03.02): Edit User Profile
* [03.03](#03.03): View User Profile Details
* [03.04](#03.04): Login to Profile

**Searching**
* [04.01](#04.01): Search for Problems or Records
* [04.02](#04.02): Searching for Problems/Records with Geolocation
* [04.03](#04.03): Searching for Problems/Records with Body Location

**Care Provider**
* [05.01](#05.01): List All Patients
* [05.02](#05.02): Add Patient
* [05.03](#05.03): Add Comment Records
***

<a name="01.01"></a>

|TYPE|DESCRIPTION|
|--- |--- |
|ID|01.01|
|Name|Create a Problem|
|Actors|Patient|
|Goal|Let the patient create a problem to record info and progress about one of their medical issues. Problems have a title, date started, and a brief description. (Optional information: Body Photo(s) and geo-location)|
|Trigger|Patient clicks “Record Problem” (button).|
|Precondition|Patient is registered with a care provider and has a problem|
|Postcondition|A problem is created with status of "Issue"|
|Basic Flow|<ol><li>App provides form for patient to enter title, start date, description, Body Photo(s), geo-location</li><li>Once form is valid, Patient clicks submit button. Patient is redirected to the new problem page</li></ol>|
|Exception Flow|Invalid Form Exception: Patient is asked to fill out required fields|
|Qualities|System responds within 1 second|
|Constraints|Title must be max 30 characters, description max 300 characters. Limits enforced while entering data into form.|
|Related User Stories|01.01.01 to 01.01.03|

<a name="01.02"></a>

|TYPE|DESCRIPTION|
|--- |--- |
|ID|01.02|
|Name|View All Problems|
|Actors|Patient, Care Provider|
|Goal|Let the patient view all of their problems or care provider view all of their specified patient's problems|
|Trigger|If User is Patient:<ul><li>When User logs in</li></ul>If User is Care Provider:<ul><li>When User clicks on Patient in Patient List View</li></ul>|
|Precondition|Patient whose Problems are being used exists|
|Postcondition|User is given Problem List View|
|Basic Flow|<ol><li>App starts new Problem List View</li><li>App attaches problems to Problem List View and presents it|
|Notes|Possibly add support for pagination of problems|
|Related User Stories|01.02.01, 07.01.02|

<a name="01.03"></a>

|TYPE|DESCRIPTION|
|--- |--- |
|ID|01.03|
|Name|View Problem|
|Actors|Patient, Care Provider|
|Goal|Let the patient view all of the records for one of their given problems or let the care provider view all records for a problem of their specified patient. Also show the problem's title, description, photo, etc.|
|Trigger|When the User clicks on a Problem in Problems list|
|Precondition|User wants to view records|
|Postcondition|Problem View for selected Problem is displayed|
|Basic Flow|<ol><li>New view pops up</li><li>System populates view with Records</li></ol>|
|Related Artifacts|[02.01](#02.01)|
|Related User Stories|02.01.01|

<a name="01.04"></a>

|TYPE|DESCRIPTION|
|--- |--- |
|ID|01.04|
|Name|Edit Problem|
|Actors|Patient|
|Goal|Let the patient update the information for their problem|
|Trigger|When an patient clicks on "Edit problem" button|
|Precondition|The "Edit Problem" button is clicked|
|Postcondition|Patient updates local database with new problem information|
|Basic Flow|<ol><li>Patient clicks on "Edit Problem" button</li><li>App displays form for Patient to edit</li><li>Patient clicks "Save Edit" button and updates local database and list|
|Related Artifacts|[01.03](#01.03)|
|Qualities|System responds within 1 second|
|Constraints|Title must be max 30 characters, description max 300 characters. Limits enforced while entering data into form.|
|Related User Stories|01.03.01|

<a name="01.05"></a>

| TYPE | DESCRIPTION |
| --- | --- |
| ID | 01.05 |
| Name | Delete Problem |
| Actors | Patient |
| Goal | Let the patient delete one of their problems |
| Trigger | When an actor clicks on "Delete Problems" button |
| Precondition | The "Delete Problem" button is clicked |
| Postcondition | Problem is deleted from list and updates database |
| Basic Flow | <ol><li>User clicks on "Delete Problem" button</li><li>App sends information to local database and updates list by calling local database</li></ol> |
| Related Artifacts | [01.02](#01.02) |
| Qualities | System responds within 1 second |
|Related User Stories|01.04.01|

<a name="01.06"></a>

|TYPE|DESCRIPTION|
|--- |--- |
|ID|01.06|
|Name|Slideshow Mode|
|Actors|Patient|
|Goal| Let the user "animate" changes to a doctor through a slideshow mode that shows each photo associated with the problem upon interaction|
|Trigger|When actor clicks "show slideshow" button on Problem view|
|Precondition|User wants to see slideshow of all photos associated with Problem|
|Postcondition|System shows a view that lets actor animate photos over time|
|Basic Flow|<ol><li>System gets all photos associated with Problem</li><li>System displays earliest photo and previous/next/exit buttons</li><li>User presses "next" button</li><li>System hides current photo and displays chronologically-next photo</li><li>Goto 3 until all photos exhausted</li><li>User clicks exit button</li><li>System returns actor to Problem view</li></ol>|
|Alternate Flow 1|If system displays earliest photo and user clicks "previous" buttton:<br /><ul><li>System does nothing</li></ul>|
|Alternate Flow 2|If system displays earliest photo and user clicks "next" buttton *n* times, followed by the "previous" button once:<br /><ul><li>System hides current photo and displays chronologically-previous photo</li></ul>|
|Related Artifacts|[02.01](#02.01)|
|Related User Stories|02.10.01|

<a name="01.07"></a>

|TYPE|DESCRIPTION|
|--- |--- |
|ID|01.07|
|Name|View All Record Locations|
|Actors|Patient, Care Provider|
|Goal|Allow the User to see a map of all records for a patient that have locations|
|Trigger|Patient clicks "View record locations" button in Problem List View Care provider clicks "View record locations" button in Patients List View|
|Precondition|User is on View all problems or View all Patients page|
|Postcondition|A map is shown containing locations of all records for the selected patient|
|Basic Flow|<ol><li>User clicks "View all record locations" button<li>System displays map with all record locations for given patient</li></ol>|
|Related User Stories|10.03.01|

<a name="02.01"></a>

|TYPE|DESCRIPTION|
|--- |--- |
|ID|02.01|
|Name|Add Record to Problem|
|Actors|Patient|
|Goal|Let the patient add records (photos, locations, comments) to problems.|
|Trigger|When a patient clicks on "Add Record" button|
|Precondition|Problem to be associated with record exists.|
|Postcondition|Record is added to list of records associated with problem.|
|Basic Flow| <ol><li>User clicks on "Add Record" button</li><li>Form to add record opens, with ability to set title, description, photos, body location, and geo-location</li><li>User enters title and description</li><li>User optionally adds geo-location, body locations, and photos by click "add" buttons</li><li>User clicks save button</li><li>App uses data (and a generated timestamp) to create Record and add it to Problem's Record list</li><li>User is returned to Problem page</li></ol>|
|Includes|[02.02](#02.02), [02.03](#02.03)|
|Related Artifacts|[01.03](#01.03)|
|Qualities|System responds within 1 second|
|Constraints|Title must be max 30 characters, description max 300 characters. Limits enforced while entering data into form.|
|Related User Stories|01.05.01, 02.02.01 to 02.06.01, 02.08.01, 09.01.01, 10.01.01|

<a name="02.02"></a>

|TYPE|DESCRIPTION|
|--- |--- |
|ID|02.02|
|Name|Add Photo to Record|
|Actors|Patient|
|Goal|Let the patient add a photo of the medical issue at a certain point in time to the record|
|Trigger|User clicks "take photo" button on Records form|
|Precondition|Record is being created|
|Postcondition|Record has associated photos; Record form shows new taken photo|
|Basic Flow|<ol><li>System opens up camera with overlay of old photo, if its exists</li><li>User takes photo</li><li>System compresses photo if it is larger than 65536 bytes (256x256)</li><li>System returns actor to Record form</li></ol>|
|Exception Flow|<ul><li>If app does not have camera permissions, ask for access. If denied, return to Record form.</li><li>If maximum photos for record is reached, display warning to patient and don't add photo</li></ul>|
|Extends|[02.01](#02.01)|
|Related User Stories|02.06.01, 02.09.01, 09.01.01, 09.01.02, 09.03.01|

<a name="02.03"></a>

|TYPE|DESCRIPTION|
|--- |--- |
|ID|02.03|
|Name|Add Body Locations to Record|
|Actors|Patient|
|Goal|Let the patient add a body location for a given record.|
|Trigger|User clicks the "add body locations" button on Records form|
|Precondition|Record is being created|
|Postcondition|Record has associated body locations; Record form shows image of body location to indicate it has been set|
|Basic Flow|<ol><li>User chooses body location photo</li><li>System displays chosen photo and prompts User to choose specific location</li><li>User chooses location</li><li>System stores this as a body location for the record</li></ol>|
|Exception Flow|1.1 User chooses invalid photo file<br/> 1.2 Reset photo selection and go back to 1|
|Extends|[02.01](#02.01)|
|Related User Stories|02.04.01, 11.01.01 to 11.04.01|

<a name="02.04"></a>

|TYPE|DESCRIPTION|
|--- |--- |
|ID|02.04|
|Name|Add Geo-Location to Record|
|Actors|Patient|
|Goal|Let the patient add a geo-location associated with a given record|
|Trigger|User clicks the “add geo-location” button on Records form|
|Precondition|Record is being created|
|Postcondition|Record is associated with the given geo-location; The geo-location on a map is displayed to the user in the record form|
|Basic Flow|<ol><li>System displays map of their nearby area and prompts User to choose the geo-location</li><li>User specifies geo-location</li><li>System stores this as a geo-location for the record</li></ol>|
|Exception Flow|1.1 User has location services permission disabled<br/> 1.2 User is asked to allow app to use location services<br /> 1.3 Go back to 1 if User accepts, otherwise navigate back to record screen|
|Extends|[02.01](#02.01)|
|Related User Stories|10.01.01, 10.02.01|

<a name="02.05"></a>

|TYPE|DESCRIPTION|
|--- |--- |
|ID|02.05|
|Name|View Record|
|Actors|Patient, Care Provider|
|Goal|Allow User to view a given Record|
|Trigger|User clicks a Record in Record List View|
|Precondition|User wants to view Record, and has permission to view this User's details|
|Postcondition|Record is viewed by User|
|Basic Flow|<ol><li>User clicks on Record</li><li>System opens up Record View, displaying geo-location on map, photos, text details, etc</li></ol>|
|Related Artifacts|[01.03](#01.03), [02.06](#02.06)|
|Related User Stories|10.02.01|

<a name="02.06"></a>

|TYPE|DESCRIPTION|
|--- |--- |
|ID|02.06|
|Name|Edit Record|
|Actors|Patient|
|Goal|Allow User to edit Record|
|Trigger|User clicks on "edit" button in Record View|
|Precondition|User wants to change Record, and Record belongs to user|
|Postcondition|System updates Record in Local Database|
|Basic Flow|<ol><li>User clicks on "edit" button</li><li>System opens up Edit Record View, displaying form similar to Add Record View (except with existing details filled in)</li><li>User enters new details and hits "save" button</li><li>System takes details and applies them to Local Database, returning User to Record View</li></ol>|
|Exception Flow|If User attempts to edit geo-location while location permissions not granted, system asks for grant.|
|Constraints|Title must be max 30 characters, description max 300 characters. Limits enforced while entering data into form.|
|Related Artifacts|[02.05](#02.05)|
|Related User Stories|08.01.01|

<a name="03.01"></a>

|TYPE|DESCRIPTION|
|--- |--- |
|ID|03.01|
|Name|Create Profile|
|Actors|Patient, Care Provider|
|Goal|Let the User make a Profile to gain access to app's core functions|
|Trigger|User clicks on "Create Profile" option|
|Precondition|User does not have a Profile|
|Postcondition|System creates Profile for User|
|Basic Flow|<ol><li>User clicks on "Create Profile" option when app starts</li><li>System gives create Profile form for User to fill out</li><li>User fills in username, password, phone number, email address, and type (Patient or Care Provider)</li><li>User submits form</li><li>System creates Profile and redirects User into the app</li></ol>|
|Exception Flow|4.1. Invalid Username<br/>&nbsp; 4.1.1 Notify User that username is invalid<br/>&nbsp; 4.1.2 Goto step 2<br/>4.2. Invalid Email<br/>&nbsp; 4.2.1 Notify User that email is invalid<br/>&nbsp; 4.2.2 Goto step 2<br/>4.3. Invalid Phone Number<br/>&nbsp; 4.3.1 Notify User that phone number is invalid<br/>&nbsp; 4.3.2 Goto step 2<br/>4.4 Invalid Password<br/>&nbsp;4.4.1 Notify User that password is invalid<br/>&nbsp;4.4.2 Goto step 2|
|Constraints|Username must not already be in use, &ge;8 and &le;20 characters and contain no special characters and cannot be empty</br>Password must be &ge;5 and &le;20 characters, must not contain spaces|
|Related User Stories|03.01.01 to 03.01.03|

<a name="03.02"></a>

|TYPE|DESCRIPTION|
|--- |--- |
|ID|03.02|
|Name|Edit Profile|
|Actors|Patient|
|Goal|Allow user to update/change their User data|
|Trigger|User clicks the "edit profile" option from the Problems List view|
|Precondition|User has a Profile and is already logged in|
|Postcondition|Account is updated with the new account information inputed by the user|
|Basic Flow|<ol><li>User Clicks on "Edit Profile" option on the Problems List view<li>System shows Edit Profile View with all fields filled with appropriate information<li>User edits and submits changes<li>System updates account information, and takes user back to Problems List view</li></li></ol>|
|Exception Flow|3.1 Incorrect Form Exception: User is asked to enter all fields required and all fields to have correct input|
|Related User Stories|03.02.01|

<a name="03.03"></a>

|TYPE|DESCRIPTION|
|--- |--- |
|ID|03.03|
|Name|View a Profile|
|Actors|Patient, Care Provider|
|Goal|To see another User's contact information|
|Trigger|Accessing User clicks on "see contact info" button|
|Precondition|Accessing User wants to view contact info, and has permission to view Profile|
|Postcondition|A contact info page pertaining to the username clicked on is displayed to the User|
|Basic Flow|<ol><li>User clicks on "see contact info" button</li><li>System displays page containing contact info the User that was clicked on</li></ol>|
|Related User Stories|03.03.01|
|Issues|Adjust UI demo image 4/5|

<a name="03.04"></a>

|TYPE|DESCRIPTION|
|--- |--- |
|ID|03.04|
|Name|Login to Profile|
|Actors|Patient, Care Provider|
|Goal|Let the User login to their profile|
|Trigger|User clicks on "Login to Profile" option|
|Precondition|User has created a Profile|
|Postcondition|User successfully logs into the app with their profile|
|Basic Flow|<ol><li>User clicks on "Login to Profile" option when app starts</li><li>System displays login screen for user</li><li>User fills in their email and password<li>System logs the User into the system</li></ol>|
|Exception Flow|3.1. Email not found<br/>&nbsp; 3.1.1 Notify User that there is no profile associated with the given email<br/>&nbsp; 3.1.2 Goto step 3<br/>3.2. Invalid password<br/>&nbsp; 3.2.1 Notify User that the given password does not match with the given email<br/>&nbsp; 3.2.2 Goto step 3<br/>|
|Related User Stories|03.01.01|

<a name="04.01"></a>

|TYPE|DESCRIPTION|
|--- |--- |
|ID|04.01|
|Name|Search for Problems or Records|
|Actors|Patient, Care Provider|
|Goal|Allow User to look up problem/record by keyword|
|Trigger|User clicks on search button at the top of the screen|
|Precondition|User is already logged in|
|Postcondition|Problems/Records that correspond to the keywords will be displayed|
|Basic Flow|<ol><li>User clicks on "Search" button on Problems List View<li>System takes User to Search View</li><li>User enters in keywords pertaining to the search<li>System displays all of the problems/records that pertain to the search that the User has authorization to access</ol>|
|Related User Stories|04.01.01|

<a name="04.02"></a>

|TYPE|DESCRIPTION|
|--- |--- |
|ID|04.02|
|Name|Searching for Problems/Records with Geolocation|
|Actors|Patient, Care Provider|
|Goal|Search for problems/records with specified keywords that are near the specified Geolocation|
|Trigger|User clicks on search button at the top of the screen|
|Precondition|User is already logged in|
|Postcondition|Problems/Records that correspond to the keywords and Geolocation will be displayed|
|Basic Flow|<ol><li>User Clicks on "Search Problem/Record button" on List all problems page<li>System takes User to Search Problems/Records View</li><li>User enters in keywords pertaining to the search including Geolocation<li>System displays all problems/records that pertain to the search</ol>|
|Extends|4.01|
|Related User Stories|04.02.01|

<a name="04.03"></a>

|TYPE|DESCRIPTION|
|--- |--- |
|ID|04.03|
|Name|Searching for Problems/Records with Body Location|
|Actors|Patient, Care Provider|
|Goal|Search for problems/records with specified keywords that are associated with specified Body Location|
|Trigger|User clicks on search button at the top of the screen|
|Precondition|User is already logged in|
|Postcondition|Problems/Records that correspond to the keywords and Body Location will be displayed|
|Basic Flow|<ol><li>User Clicks on "Search Problem/Record button" on Problems List view<li>System takes User to Search Problems/Records View</li><li>User enters in keywords pertaining to the search including Body Location<li>System displays all problems/records that pertain to the search</ol>|
|Exception Flow||
|Extends|4.01|
|Related User Stories|04.03.01|

<a name="05.01"></a>

|TYPE|DESCRIPTION|
|--- |--- |
|ID|05.01|
|Name|List all Patients|
|Actors|Care Provider|
|Goal|List all Patients that are assigned to the current Care Provider|
|Trigger|Care Provider logs in|
|Precondition|Care Provider has an account|
|Postcondition|All Patients that are assigned to the Care Provider are listed|
|Basic Flow|<ol><li>User has logs in<li>System displays all Patients that are assigned to the Care Provider</ol>|
|Exception Flow||
|Extends||
|Related User Stories|06.01.01|

<a name="05.02"></a>

|TYPE|DESCRIPTION|
|--- |--- |
|ID|05.02|
|Name|Add Patient|
|Actors|Care Provider|
|Goal|Add new Patient to the list of Patients that are assigned to the Care Provider|
|Trigger|User clicks "Add Patient" button on the "List all Patients" view|
|Precondition|Patient has a Profile|
|Postcondition|List of Patients that are assigned to the Care Provider has been updated with new Patient|
|Basic Flow|<ol><li>User clicks "Add Patient" button<li>System takes user to "Add Patient" View<li>User fills in appropriate information about Patient being added and submits form<li>System updates List of Patients that are assigned to the Care Provider</li></li></ol>|
|Exception Flow|3.1 Incorrect Form Exception: User is asked to enter all fields required and all fields to have correct input|
|Extends||
|Related User Stories|07.01.01|

<a name="05.03"></a>

|TYPE|DESCRIPTION|
|--- |--- |
|ID|05.03|
|Name|Add Comment Records|
|Actors|Care Provider|
|Goal|Add a Comment Record in a Patient's Problem|
|Trigger|User clicks "Add Comment Record" button in List all Patient Problems View|
|Precondition|User has selected a Patient and is currently viewing the Patients List of Problems|
|Postcondition|A Comment Record has been added to the Patient's List of Problems|
|Basic Flow|<ol><li>User clicks "Add Comment Record" button in List all Patient Problems View<li>System takes user to "Add Comment Record" View<li>User fills in Comment field and submits form<li>System updates List of Patients that are assigned to the Care Provider</li></li></ol>|
|Exception Flow|3.1 Incorrect Form Exception: User is asked to enter all fields required and all fields to have correct input|
|Extends||
|Related User Stories|07.01.03|
|Notes|Might need restriction on comment length (not specfied in project description)|