We have finished all user stories/use case requirements. From Part 4 to Part 5, we were able to add the rest of the features that we needed (searching, working offline functionality, as well as the new requirements that were added for part 5). We have also made sure to put in sanity checks (maximum, minimum lengths of specific fields). Another Wow Factor was added for P5 which is allowing a Care Provider to import Patients through their contact list: [found here](https://github.com/CMPUT301F18T07/TheIrisProject/pull/152) and in the Use Cases.

One bug we are aware of due to complex app navigations:
1. the Wow Factor importing of Patients can sometimes cause a crash when importing and then clicking a Patient and one of their problems. Upon restart of the app, everything works as normal.

Note: Also, before our 4pm submission we had a completely working geo-location search but accidentally had test data in the query --> it was querying with a distance of 1951km. We have changed it to 25km to be the default. 

All code is documented properly to ensure good maintainability in the future.

