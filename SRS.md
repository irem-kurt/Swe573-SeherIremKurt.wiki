## Introduction
This page is to document the functional requirements of Community specific information management system.

## Descriptions 
* Content: Contributions in the form of text or various media types.
* Community: A collective of individuals sharing common interests.
* Creator: Administrator of a community, whether originally established or subsequently appointed by the initial creator.
* Moderator: A designated user responsible for overseeing content within a community.
* User: An individual utilizing the platform.
* Profile: Personal pages created by users to represent their information.
* Standard Search: Keyword-based exploration across communities or users.
* Advanced Search: Template-driven search, enabling specific queries such as posts within a particular community with image fields.
* Template: A framework established by the community creator, guiding members in structuring their posts and comprising mandatory and/or optional fields.
## Functional Requirements
The requirements are consist of the following sections;
* Sign up and Login
* User Abilities
* Search
* Private and Public Communities
* Creating A Community
* Posts
* Reporting abuse
* Feed
* Content Creation and Management

### Sign up and Login
1. Visitors shall be able to sign up the website.
1. Users shall be able to login the website.
1. Users shall use their e-mail and password to login to the website.
1. User shall login to the system once they correctly enter the credentials.
1. Users shall not use their username and password to login to the website.
1. The system shall check existing usernames and emails to prevent duplicate users when there is a new account.
1. If a user signs up successfully, the system shall navigate to the login screen.
1. If a user is on the sign-up page and s/he provides an existing email address the system shall display a warning message as "This email address is already registered."
1. If a user on the sign-up page and s/he provides a non-English character in the password the system shall display a warning message as "Invalid character."
1. If user does not provide correct password, the system shall display a warning message as "This password is not correct."
1. If a user attempts login in successfully, the system shall navigate to the main screen.
1. If user does not provide an email address, then the system shall display a warning message as "The email address is missing." in both register and login page.
1. If user does not provide a password, then the system shall display a warning message as "The password is missing." in both register and login page.

### User Abilities
1. Type of users shall be User, Moderator, Community builders.
1. Community builders shall be the initial moderator but then they shall transfer moderation to the others if wanted.
1. Moderators shall transfer ownership before they delete their account.
1. Moderator shall be able to remove a community member if the community member does not comply with the community rules.
1. Moderator shall be able to assign moderator role to various community members.
1. Users shall have a profile page.
1. Users shall have personal pictures.
1. Users shall have their actual or nicknames.
1. Users should be able to edit username, email and profile picture.
1. A registered user shall be able to create community with the following information: unique community name, short description, privacy rules.
1. User shall be able to post content.
1. User can delete or edit her/his posts and comments
1. Users shall be able to follow each other.
1. User shall be able to delete his/her account.

### Search
1. User shall search for posts and communities.
1. User shall do advanced search by selecting the template items to be searched, and then typing in the keywords for those items before initiating the search.
1. Users shall be able to search events by delivery time.
1. Users shall be able to search and filter communities.
1. Users shall be able to search and filter communities from main screen.
1. Users shall not be able to search and filter posts from main screen.
1.User shall search by entering a keyword into the search box and then clicking on the search button.

### Private and Public Communities 
1. Communities shall be private and public.
1.  Communities shall have unique names.
1.  Communities shall include posts with the post ids.
1.  Users shall join private communities by only invitation.
1.  Moderator shall be the only one that approve invitations.
1.  Users shall join multiple communities.
1.  Approving to join the private communities shall be provided by moderators of that communities.
1.  The system shall have a default template with the following fields: title, description and image.
1. On the Create Community page, users shall select the community privacy as private.

### Creating A Community
1.  User shall create a community if it doesn't already exist.
1.  On the main page, s/he shall click on the create community button to create a community.
1. On the Create Community page, users shall click on the add template button to add a template to that community.
1. On the Create Community page, when they click on the add template button, the system shall navigate to the create template page.
1. On the Create template page, if users want to add new sections, they shall click on the add field button to add a field to that template.
1. On the Create template page, users shall save the content by clicking save button.
1. On the Create Community page, when users click on the save button the system shall navigate to that community page.
1. On the add field section, the user shall determine mandatory fields by clicking mandatory button in the related boxes.

### Posts 
1.  Posts shall have a unique post ID.
1.  The system shall assign a unique post ID to newly created post when a post is created by a user. 
1.  Post shall have location, text and picture.
1.  Users shall be able to comment on other posts.
1.  Upvoting and downvoting of posts shall be possible for users. 

### Reporting abuse
1.  User shall report an abuse to moderator.
1.  Moderators shall be able to view the abuse reports.
1.  Moderators must respond to abuse reports and inform the reporter of an abuse.

### Feed
1.  The feed shall be consisting of user-generated content data.
1.  The feed shall show random public communities.
1.  The feed shall show random posts from communities available in the system after the registration.
1.  The feed shall show random communities with the name, pictures and number of members icon.

### Content Creation and Management
1. Mandatory fields shall be shown with "*" if they are left empty.
1. The user shall enter a link input if there is a link input field.
1. The user shall enter an image input by clicking on the select image button and selecting the image in PNG format on the local computer if there is an image input field.
1. The user shall enter an audio input by clicking on the select audio button and selecting audio in MP4 format on the local computer if there is an audio input field.
1. The user shall enter a video input by clicking on the select video button and selecting a video in MP4 format on the local computer if there is a video input field.
1. The user shall be able to enter text in upper of lower case if there is a text input field.
1. The user shall enter a date-time input including year, month, day, hour, minute, second, and time zone if there is a date-time input field.
1. The system shall create a post on that community when the user fills in all the mandatory fields and clicks on the create post button.
1. The system shall display an error message as "All mandatory fields must be filled" if the user does not fill in at least one mandatory field and clicks on the create post button.



