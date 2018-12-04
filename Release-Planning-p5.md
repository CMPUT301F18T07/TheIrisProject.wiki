We have finished all user stories/use case requirements. From Part 4 to Part 5, we were able to add the rest of the features that we needed (searching, working offline functionality, as well as the new requirements that were added for part 5). We have also made sure to put in sanity checks (maximum, minimum lengths of specific fields). Another Wow Factor was added for P5 which is allowing a Care Provider to import Patients through their contact list: [found here](https://github.com/CMPUT301F18T07/TheIrisProject/pull/152) and in the Use Cases.

Two bugs we are aware of due to complex app navigations:
1. the Wow Factor importing of Patients can cause a crash when importing and then clicking a Patient and one of their problems. Upon restart of the app, everything works as normal.
2. Logout and repeat-registering can cause a crash, upon reopening the app the app is logged in as normal to that new user. A major reason this occurred is because we were not planning to have a login feature since we had Transfer Codes but kept it to help for demo purposes.

Note: Also, before our 4pm submission we had a completely working geo-location search but accidentally had test data in the query --> it was querying with a distance of 1951km. We have changed it to 5km to be the default. 

All code is documented properly to ensure good maintainability in the future.

