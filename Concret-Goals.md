For our project, we plan to use our Amazon Instance to create and host a web app which allows users to create, and log in to an account to play a game. The site will consist of three pages; Login, Account Setup and the Game Page. Although our goal is to allow users to connect to the Game Page, our focus will be less on the game itself and more on the login and data storage process. This means that our testing goals will revolve around ensuring that users can create and log in to their accounts to access their own instance of the game, and that their data remains consistent and safe.

What follows is the list of Project Goals which will be manually tested to ensure the success of our project. 

	Main Project Goals
	-Account Creation correctly stores user data.
	-Passwords are safely stored with secure hashing and salt.
	-Login safely queries database and returns user session.
	-Game is accessible only to users with a valid session.
        
        -Added: create self-signed certificate and implement HTTPS.
        -Added: Use cookies as part of session management.

        ## The added goals were from communication with instructor Steve.
	
	Stretch Goals
	-Game properly functions within the user's browser
	-Users are able to easily send bug reports

Comment: All goals described above were met. We only set up two pages (i.e. one for both login and signup and the other for
game) instead of three pages as proposed because of time constraints and avoidable un-necessity.