### Models

**User**:
A person that operates the app. Divided into Patients and Care Providers.

**Patient**:
A User that uses the app to document medical issues.

**Care Provider**:
A User that uses the app to keep track of and refer to assigned patients and their medical issues.

**Profile**:
A set of data associated with a User. Includes username, phone number, email address, and User type. Acts like a physical representation of a User; Users log/sign into a Profile in order to use the app's core functions.

**Task**:
A Patient-created object that helps describe a medical issue, and has restraints on its title and description length.
Problems and Records are both Tasks.

**Problem**:
A Task that broadly encompasses a medical issue. Problems have associated Records.

**Record**:
A Task that represents a single instance/occurrence of a Problem. Records belong to one Problem.

**Body Photo**:
A picture that helps show the general scope of a Problem. Body Photos belong to one Problem, and are thus associated with all of that one Problem's Records.

**Record Photo**:
A picture that illustrates a Record; the meat of a Record. The subject of a Record Photo exists inside one of the Record's associated Body Photo (i.e. one of the Record's Problem's Body Photos). Record Photos belong to one Record.

**Body Location**:
A property of Records; indicate where exactly (i.e. what coordinates) the subject of a Record Photo is on a Body Photo. Body Locations belong to one Record.

**Slideshow Mode**
A viewing of all Record Photos within a Problem. Allows the user to view all Record Photos within a Problem.

### Views

**Problems List View**
Screen view that lists all the problems that a Patient has.

**Problem View**
Screen view that list all the Records associated with the Problem.

**Record View**
Screen view that displays the information related to the Record (i.e, title, description, Record Photos, Body Location, Geo-location).

**Slideshow View**
Screen view that presents all Record Photos associated to the Problem.

**Record Locations View**
Screen view that presents a map showing all the locations in which a Record is associated with.

**Create Problem View**
Screen view that display fields for the User to enter into to create a Problem.

**Edit Problem View**
Screen view that displays fields for the User to edit and resubmit information about a Problem. These fields are filled with the current information about the Problem.

**Delete Problem View**
Pop-up that confirms with the User their request to delete the Problem.

**Add Record View**
Screen view that displays fields for the User to enter information about a Record.

**Add Record Photo View**
Camera view that allows the User to take a Record Photo.

**Add Record Geo-Location View**
Map view that allows the User to choose the location to associate a Record too.

**Add Record Body Location View**
Screen view that allows the User to chose a Body Location on a Body Photo.

**Edit Record View**
Screen view that displays fields for the User to edit and resubmit information about a Record. These fields are filled with the current information about the Record.

**Create Profile View**
Screen view that displays fields for the User to enter information about the Profile they want to create.

**Edit Profile View**
Screen view that displays fields for the User to edit and resubmit information about a Profile. These fields are filled with the current information about the Profile.

**Profile View**
Screen view that displays information about the Profile the User has chosen.

**Login View**
Screen view that displays fields for the User to enter email and password to log into the Profile.

**Search View**
Screen view that allows the User to enter in keywords to search for Problems/Records.

**Patients List View**
Screen view that lists all Patients that are associated with the Care Provider (current User).

**Add Patient View**
Screen view that displays fields for the User (Care Provider) to fill with information about a Patient they want to track.

**Add Record Comment View**
Screen view that allows the user (Care Provider) to fill in fields with information about the Record Comment they want to create.

**Notification Views**
Pop-up view that indicates that the user has incorrectly filled out a field or has performed an action that cannot be performed.

### Miscellaneous

**Local Database**:
File(s) on the User's device that hold data for all Models. All updates to Models as a result of User actions are applied to (and only to) the Local Database.

**Cloud Database**:
Online storage that holds Model data. Changes to the Local Database are periodically pushed to the Cloud Database (if the User's device is connected to the Internet); this process is independent from the User's actions.

***

### Copyright

Copyright 2018 CMPUT301F18T07

Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the "Software"), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.