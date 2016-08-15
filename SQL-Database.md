# Known Issues
There is currently nothing to stop users from spamming our database with account
creations. Future users should look into adding email verification, as well as
verification that a user is not a robot (captcha).

# Switch From aws to ix
The original plan for this project, was to use the A3 instance (puppet master) to
host our SQL server for the other instances to access for login information. After
unsuccessfully trying to configure the Amazon preset security settings to allow our
other instances to connect through SQL the idea was dropped, and it was decided to
move over University of Oregons ix System to host the database instead.

# Connection Information Security
The connection data for this instance has not been uploaded to github, and has been
manually added to each instance at var/www/connectionData.php, this file contains
the password to connect to the database with simple add/select privleges.

# Database Schema
This database has only one table called users, with a varchar column for username 
and password respectively.  Passwords are to be stored AFTER being hashed only,
but SQL does not enforce this itself. This means that if a user loses their password
they must create a new account.

This schema does NOT currently allow for users of different pivileges, only
verification of whether they are allowed to access the game page.

# Database Administration
The SQL account which this project uses has been given permission to use SELECT and
INSERT privileges only. Any further tasks will require login to an administrator account.
