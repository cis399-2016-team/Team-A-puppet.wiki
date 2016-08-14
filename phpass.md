

This project currently uses [http://www.openwall.com/phpass/](Phpass) to hash passwords before storing and querying our database.

Phpass should be secure enough for our purposes, but it is by no means infallible.
Our first attempt for security was to use Sodium, which is more intensive, but
after running into difficulties within our short timeframe it was decided that
Phpass is much simpler and easier to deploy.

Note that it should still be stressed that the information for our site is not
completely secure so we highly recommend that users use a password which is
unique to our site.