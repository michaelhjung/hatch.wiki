## Users
### Sign Up
* As an unregistered and unauthorized user, I want to be able to sign up or create a user account for the website via a sign-up form.
  * When I'm on the `/signup` page/modal:
    * I would like to be able to enter my first name, last name, username, email, preferred password, and profile picture on a clearly laid out form.
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries.
### Log in
* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the `/login` page/modal:
    * I would like to be able to enter my email/username and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the lob-up form.
  * When I enter invalid data on the log-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries.
### Demo User
* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the `/signup` and `/login` pages to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on the home page:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.
### Log Out
* As a logged in user, I want to log out via an intuitive way by clicking on the user profile button near the top of the page.
  * While on any page of the site:
    * I can log out of my account and be redirected to the home page.
### Enter First Room
* As a logged in user, I want to be able to enter the first room in the game by clicking on the `Enter Room 1` button.
  * This button should be there even if there is a `Last Entered Room` button, in case I want to re-start from the 1st room.
### Enter Last Entered Room
* As a logged in user, I want to be able to enter the last room I left off in the game by clicking on the `Last Entered Room` button.
  * This button also shows which room # I left off in.
  * This button only appears if, as a user, my last room entered was not room 1.
  * This button will disappear if I re-enter room 1, which will then become my new `Last Entered Room` and only the `Enter Room 1` button will be shown (so there is no redundant data).
### Reset User Game Data
* As a logged in user, I want to be able to reset my game data with a button.
  * This button should confirm if I actually want to reset my game data, in case it was an accidental click.


## Notes
### Create Notes
* As a logged in user, I want to be able to post helpful notes for helping remember clues I find.
  * I will have access to create notes in the "notes" section with a convenient and intuitive "+" icon button.
    * When I click the "+" icon, I will have access to a create note form that lets me fill out the details to create a note.
  * When I enter invalid data on the create note form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries.

### Viewing Notes
* As a logged in user, I want to be able to view created notes for helping remember clues I find.
  * This will be located towards the bottom of the screen in a section labeled "notes".

### Updating Notes
* As a logged in user, I want to be able to update my notes if desired.
  * I will have access to update notes in the "notes" section with a convenient and intuitive "pencil" icon button.
    * When I click the "pencil" icon, I will have access to an update note form that lets me fill out the details to update the note.
  * When I enter invalid data on the update note form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries.

### Deleting Notes
* As a logged in user, I want to be able to delete my notes if desired.
  * I will have access to delete notes in the "notes" section with a convenient and intuitive "trash" icon button.
    * When I click the "trash" icon, I my item will be deleted and removed from my "notes" section.


## Items
### Create Items
* As a logged in user, I want to be able to create items to help me advance in the game.
  * I will have access to create items in the "items" section with a convenient and intuitive "+" icon button.
    * When I click the "+" icon, I will have access to a create item form that lets me fill out the details to create an item.
  * When I enter invalid data on the create item form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries.

### Viewing Items
* As a logged in user, I want to be able to view created items to remember what items I created and is associated with my user account.
  * This will be located towards the bottom of the screen in a section labeled "items".

### Updating Items
* As a logged in user, I want to be able to update my item details if desired.
  * I will have access to update items in the "items" section with a convenient and intuitive "pencil" icon button.
    * When I click the "pencil" icon, I will have access to an update item form that lets me fill out the details to update the item.
  * When I enter invalid data on the update item form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries.

### Deleting Items
  * I will have access to delete items in the "items" section with a convenient and intuitive "trash" icon button.
    * When I click the "trash" icon, I my item will be deleted and removed from my "items" section.
* As a logged in user, I want to be able to delete my items if they are no longer needed.
