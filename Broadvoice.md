Challenge

   ** What questions would you ask in order to clarify requirements**?
- Which fields are compulsory? The e-mail field should not be mandatory? Otherwise, the customer will not receive any access.
- Can the same e-mail address be used to register several customers?
- Shouldn't the size of the fields in the database be the same as those we accepted?
- The password should be temporary for how long?

**    Specify 5 test cases to test this requirement**
1. Validate that if the customer fills in the 3 fields correctly, the customer receives an e-mail with a temporary password.

2. Validate that point 1 has been saved correctly in the database.

3. Validate that the temporary password actually works. And that after logging in, it is possible for the user to change the password.

4. Check that all the buttons have the desired behaviour - both when creating a user and on the homepage.

5. Validate that user creation takes a maximum of 3 seconds.