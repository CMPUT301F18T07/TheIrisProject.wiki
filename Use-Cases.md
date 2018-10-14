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
<a href="#01.01.02">Use Case 2</a> and <a href="#01.01.03">Use Case 3</a>
</td>
</tr>
</tbody>
</table>