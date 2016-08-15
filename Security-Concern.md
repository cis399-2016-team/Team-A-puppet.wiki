### Password Encryption
This project currently uses [http://www.openwall.com/phpass/](Phpass) to hash 
passwords before storing and querying our database.

Phpass should be secure enough for our purposes, but it is by no means infallible.
Our first attempt for security was to use Sodium, which is more intensive, but
after running into difficulties within our short timeframe it was decided that
Phpass is much simpler and easier to deploy.

Note that it should still be stressed that the information for our site is not
completely secure so we highly recommend that users use a password which is
unique to our site.

### SQL Database
#### Known Issues
There is currently nothing to stop users from spamming our database with account
creations. Future users should look into adding email verification, as well as
verification that a user is not a robot (captcha).

#### Switch From aws to ix
The original plan for this project, was to use the A3 instance (puppet master) to
host our SQL server for the other instances to access for login information. After
unsuccessfully trying to configure the Amazon preset security settings to allow our
other instances to connect through SQL the idea was dropped, and it was decided to
move over University of Oregons ix System to host the database instead.

#### Connection Information Security
The connection data for this instance has not been uploaded to github, and has been
manually added to each instance at var/www/connectionData.php, this file contains
the password to connect to the database with simple add/select privileges.

### Self-signed SSL Certificate & HTTPS
Even though our project now can be visited through https rather than http, a self-signed
SSL certificate is not enough to be trusted and so majority of browsers would prompt to 
ask whether trust the certificate. A certificate from third-trusted-party should be 
considered to use in long run.

### Self-signed JAR Applet
Application deployment in real life has a lot of security concerns. A self-signed java 
web application is blocked by java security settings by default. To launch the game, users
have to add the web address to trusted list in java control panel. (For more information,
please refer to "User Manual" tab.) Still, a certificate from trusted-party should be used 
in long run. 

"Applet works locally but not online, and then works in http but not https."    -- by Zhibin