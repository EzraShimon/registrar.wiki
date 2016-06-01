My search page is the page that contains the search criteria, and it’s appearance does not depend on any user action or parameters.  It should work the same way every time and in all conditions, and testing it does not make so much sense.

The page that lists sessions would need to test cases in which 0-4 pieces of the different search criteria are used.  It would need to test what happens when search criteria that will return results are used in addition to search criteria that will not match any sessions.  Atleast 16 tests would be helpful for making sure that the search works when pieces of information are left out.

For enroll, it would be necessary to make sure that if two people try to enroll in a single course at the same time, only one of them is successful.  It is also important to make sure that if someone tries to enroll in a class that is already full, the system does not allow them to.

Example Tests:

Given my search form contains do selections for limiting the offerings
When I search the website for a list of course offerings
Then the website should display all offerings.

Given my database contains seed data
When I search the website for a list of course offerings
Then the website should query the database.

Given an offering exists
When I try to enroll in the offering
Then the website should access the database entry for the offering.

Given there are spots available in said offering
When I try to enroll in the offering
Then the website should change the state of the offering.

Given there are spots available in said offering
When I try to enroll in the offering
Then the website should decrease the spots_available of said offering by one.

Given the semester field of Offering is an enum
When I add a new offering using a string
Then the offering’s semester value should have the appropriate corresponding int.