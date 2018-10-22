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

### Views

**Problems List View**

**Problem View**

**Record View**

**Slideshow View**

**Record Locations View**

**Create Problem View**

**Edit Problem View**

**Delete Problem View**

**Add Record View**

**Add Record Photo View**

**Add Record Geo-Location View**

**Add Record Body Location View**

**Record View**

**Edit Record View**

**Create Profile View**

**Edit Profile View**

**Profile View**

**Login View**

**Search View**

**Patients List View**

**Add Patient View**

**Add Record Comment View**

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