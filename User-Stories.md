# User Stories

## Users

### Sign Up

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/signup` page:
    * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.

  

### Log in

* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.

* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the `/login` page:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the lob-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the log-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

  

### Demo User

* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the `/signup` and `/login` pages to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on either the `/signup` or `/login` pages:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

  

### Log Out
  
* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to the landing page.


# HeartBeats

## Journals

### Creating a Journal

* As a logged in user, I want to be able to create a journal by clicking the ‘Create Journal Button’ in the journal navigation menu that will display a a text editor.
  * On the text editor, I want to name the journal in the header and fill the body with content.


### Viewing a Journal

* As a logged in user, I want to be able to view all the journals I have made in the journal navigation menu, and when I click on a journal, it will change the context of the dashboard to display the journal's content and recommended songs.


### Updating a Journal

* As a logged in user, I want to be able to edit my journal by clicking on the “Edit Journal” button that will open a text editor.
  * When I am on the text editor:
    * I should be able to see my journal's contents, and make changes to the name and body and save it.


### Deleting a Journal

* As a logged in user, I can delete a journal by clicking on the “Delete” button next to the corresponding journal in the journals navigation menu.
  * When I am redirected to the "Delete Confirmation" modal:
    * I have the option to cancel or confirm the deletion of the journal.
      * If I choose to confirm the deletion of the journal
        * The journal would be deleted and the context of the journal being displayed on the dashboard will change to a default state.
  * If I click “Cancel”, nothing will happen and the confirmation box will close. 


## Playlists

### Create a Playlist

* As a logged in user, I want to be able to create a playlist by clicking on the “Create Playlist” button in the playlist navigation menu.
  * When I am redirected to the playlist page:
    * I want to be able to name the playlist.
    * I want to be able to add and remove songs from the playlist.


### Viewing a Playlist

* As a logged in user, I want to be able to view all the playlists I have made in the playlist navigation menu, and when I click on a playlist, it will redirect me to the playlist's page.
  * When I am on the playlist's page
    * I want to see all the playlist's songs and playlist name.

### Updating a Playlist

* As a logged in user, I want to be able to edit my playlist by clicking on the “Edit Playlist” button next to the corresponding playlist.
  * When I am on the playlist's page:
    * I should be able to see edit my playlist's name and add and remove songs.

### Delete a Playlist
* As a logged in user, I can delete a playlist by clicking on the “Delete” button next to the corresponding playlist in the playlist navigation menu.
  * When I am redirected to the "Delete Confirmation" modal:
    * I have the option to cancel or confirm the deletion of the playlist.
      * If I choose to confirm the deletion of the playlist
        * The playlist would be deleted.

## Filters

### Create a Filter

* As a logged in user, I can create a filter for a journal when I create a journal.

### View a Filter

* As a logged in user I can view a journal's filters, by clicking on the "Filter" button in the filter menu.
  * When I am on the filters menu:
    * I can see all of the journal's filters.

### Update a Filter
* As a logged in user I can update a journal's filters, by clicking on the "Filter" button in the filter menu.
  * When I am on the filters menu:
    * I can add and remove items from the filter.
