The original plan for this project, was to use the A3 instance (puppet master) to
host our SQL server for the other instances to access for login information. After
unsuccessfully trying to configure the Amazon preset security settings to allow our
other instances to connect through SQL the idea was dropped, and it was decided to
move over University of Oregons ix System to host the database instead.

The connection data for this instance has not been uploaded to github, and has been
manually added to each instance at var/www/connectionData.php, this file contains
the password to connect to the database with simple add/select privleges.

Passwords for this system are stored in varchar format after being hashed.

This database has only one table called users, with a varchar column for username 
and password respectively.  