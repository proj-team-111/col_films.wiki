* **Project:** A platform that operates like a movie streaming platform but for short movies (15mins) created by college students
* **Project By:** [Team-111](https://docs.google.com/spreadsheets/d/1QBTvS2vKbzZU0AyhrLgLW9NfbqMg5EFP8fPl5VaTxVE/edit?usp=sharing)
* **Technology:** HTML, CSS, JavaScript, Python (Django)
* **[User Research Doc:](https://docs.google.com/document/d/1oBd4th1jO5UfFBgPVBH2FVQhtM2S8oiVtBkwQjTek3Q/edit?usp=sharing)** 
* **[User Research Figma File](https://www.figma.com/file/UT3M58gA5PKHyz7WbNP0QA/Proj_col_111-User-Research?node-id=0%3A1)** 
* **[Draft](https://docs.google.com/document/d/1bIj7lyvIC85FN9PqOWEQj1Af_gU9reFmk1zac11pens/edit?usp=sharing)**
***

**Movie properties:**
* Title (20 char max)
* Description (100 char max)
* Uploader
* Share and share counts
* Thumbs up and counts
* Thumbs down and counts
* Collapsible comment section
* +favorites
* +watch later
* Report
 
**Databases** [data.png.pdf](https://github.com/proj-team-111/col_films/files/9225921/data.png.pdf)

**Paginated Search:** visitors would be able to search from a search entry point. Keywords are checked against title, description and uploader as is in the database. Maximum search items returned should be 10. If more than 10 results are available, pagination should be visible to navigate results. 

**User: Unauthenticated:** This is an unregistered user with the following user experience
* Visit the platform to view basic information about the platform
* View and Interact with the documentation
* Register to view more details
* No access to use until registered
* Able to view all available movies

**User: Authenticated:** this is a registered user, verified against an external data source
* Full access to the platform
* Allow upload of short movies (not more than 15 minutes)
* User must be a verified college student
* Watch films uploaded by others
* Comments, react and share movies
* Show usage example to users (we can have a short how-to demo video)
* Allow user save data and come back to download(adopt a MyList where videos can be added to and removed from)
 
**[Pages and screens:](https://www.figma.com/file/IIWHRDB1XHrBQQnPiCI7jP/Proj-col_film-OneCube-team-library?node-id=412%3A2)**
* Sign up page 
* Sign in page
* Dashboard (featured videos, library, Mylist)
* * featured videos: list of suggested videos
* * library: videos you've started watching or completed are listed here
* * Mylist: videos you hop to watch are added here
* Landing page
* Video showing modal  
* Terms of use page
* Forgot password page
* OTP page
* Upload page

***

**Flows (user journeys)**

_Sign in_
* User signs in by inputting a personal email address and password. 
* Upon successful validation, User is taken to his dashboard, else  show message: Invalid credentials 

_Forgot password_
* User clicks on "forgot password",  and he's prompted for his email, he clicks continue and a reset link is sent to his email address
* User clicks on the reset link and is taken to a "create new password" page where he is presented with 2 entries: New Password and confirm Password
* After a new password is created, and confirmed, the user is taken to his dashboard.

_Sign up_ [UserSignUpFlow.png.pdf](https://github.com/proj-team-111/col_films/files/9225920/UserSignUpFlow.png.pdf)
* User is required to sign up with College registration number. 
* User inputs a college registration number, to be validated against a database or external data source 
* If invalid, system shows an error message that says "Invalid registration number"
* If the registration number inputted is correct or exists, the system sends user an OTP to the email associated with the registration number 
* user inputs OTP, and otp is validated, and if OK, user is prompted to create and confirm a password (must be 8 characters long, contain Upper case, lower case, alphanumerics and other characters like -@$*)
* if confirmed successfully, user us taken to dashboard

_Video upload_
* User signs into Account
* Clicks on “Upload video” button (information on the size and length of video is clearly stated)
* User selects video from System folder and User inputs caption/title
* Video begins to upload with progress toolbar(Percentage view)
* Video is done uploading 
* Status shows “In Review”
* Status changes to “Published” or “Rejected”(with reason, to guide the user on what to do)



