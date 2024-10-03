
## Glossary
* **User:** A person that has logged in using their e-mail address and password.
* **System Admin:** An administrative user role that is assigned by the developer team.
* **Visual Post:** A type of content that must include one of the supported 3d file formats along with optional title and text.
* **Text-Only Post:** A type of content that must only contain text and title for discussion purposes.
* **Category:** Pre-defined subgroups each dedicated to certain field in 3D modeling.
* **Comment:** A body of content that users can publicly share, as a response to a post or to another comment.
* **Profile:** The personal page of a user.
* **Feed:** A list of posts that are filtered and ordered in a certain way.

TODO: Add Tournament to Glossary

## 1. Functional Requirements:

### 1.1 User Requirements

* 1.1.1 Registration and Login

    * 1.1.1.1 Users without an account shall be able to:
        * 1.1.1.1.1 Register using their unique e-mail address, unique username and password.

    * 1.1.1.2 Users shall be able to:
        * 1.1.1.2.1 Login using their e-mail address and password.
        * 1.1.1.2.2 Recover their account if they have forgotten their password.

* 1.1.2 Account Actions

    * 1.1.2.1 Users shall be able to:
        * 1.1.2.1.1 Update their password.
        * 1.1.2.1.2 Log out of their account.
        * 1.1.2.1.3 Change their username once a month.
        * 1.1.2.1.4 Change their profile picture.
        * 1.1.2.1.5 Delete their account.

    * 1.1.2.2 Users shall not be able to:
        * 1.1.2.2.1 Change their e-mail address.
        TODO: Modify their tournament points/rankings...



* 1.1.3 Categories (See "1.2.1 Categories")

    * 1.1.3.1 Users shall be able to subscribe or unsubscribe to any category.
    * 1.1.3.2 Users shall be able to create posts or interact with posts in every category. (See "1.1.4 Posts")

* 1.1.4 Posts 
        TODO: Determine the name for showcase and discussion tabs
    * 1.1.4.1 Visual Posts
        * 1.1.4.1.1 Users shall be able to create and interact visual posts in each category under Showcase Tab. (See "1.2.1 Categories")
        * 1.1.4.1.2 Users shall be able to reply another visual post while creating one to start a "Challenge". TODO: Define challenge
        * 1.1.4.1.3 Users shall not be able to create a visual-post without adding a 3D file.

    * 1.1.4.2 Text-Only Posts
        * 1.1.4.2.1 Users shall be able to create and interact text-only posts in each category under Discussions Tab.
        * 1.1.4.2.2 Users shall not be able to create a text-only post with an attached file.

    * 1.1.4.3 Users shall be able to add tags to their own posts.
    * 1.1.4.4 Users shall be able to like, dislike and bookmark a post.
    * 1.1.4.5 Users shall be able to write a comment to a post. (See "1.1.5 Comments")
    * 1.1.4.7 Users shall be able to tag other users in the post.
    TODO: Specify post size restrictions

* 1.1.5 Comments

    * 1.1.5.1 Users shall be able to write comments to the posts.
    * 1.1.5.2 Comments shall contain at most 250 characters.
    * 1.1.5.3 Users shall be able to tag other users in the comment.
    * 1.1.5.4 Users shall be able to reply a comment with their comment.
    * 1.1.5.5 Users shall be able to like or dislike a comment.

* 1.1.6 Profile

    * 1.1.6.1 Users shall have a profile (personal page) visible to guests and users.
    * 1.1.6.2 At the profile, other users shall be able to see:
        * 1.1.6.2.1 User's profile picture.
        * 1.1.6.2.2 User's Tournament points. TODO: Determine the name for tournament points
        * 1.1.6.2.3 People who follow the user and the people the user follows.
        * 1.1.6.2.4 User's latest posts and comments.

* 1.1.7 Searching
    TODO: Decide semantic search structure

### 1.2 System Requirements

* 1.2.1 Categories

    * 1.2.1.1 System shall contain various categories dedicated to certain fields.
    * 1.2.1.2 Categories shall not be deleted or created by users.
    * 1.2.1.3 Categories shall have two tabs, namely Showcase and Discussions. TODO: Finalize the name
    * 1.2.1.4 Categories shall include a leaderboard based on tournament points

* 1.2.2 Posts
    * 1.2.2.1 Visual Posts
        * 1.2.2.1.1 Visual Posts shall have a 3D file in one of the supported formats.
        * 1.2.2.1.2 Visual Posts shall be created under the Showcase Tab.

    * 1.2.2.2 Text-Only Posts
        * 1.2.2.2.1 Text-Only Posts shall only have plain text as a content.
        * 1.2.2.2.2 Text-Only Posts shall be created under the Discussions Tab.

    * 1.2.2.3 Posts shall have a title.
    * 1.2.2.4 Posts shall have tags.


* 1.2.3 Search and Filtering

    * 1.2.3.1 The system shall allow users to search posts, communities and users by semantic searching.
    * 1.2.3.2 The system shall allow users to filter search results using tags and filtering options.
    * 1.2.3.3 The system shall keep the search history of every user for better searching experience.
    * 1.2.3.4 The system shall allow the user to delete their search history.
    * 1.2.3.5 The system shall allow to opt-out history tracking.

         
* 1.2.4 Feed

    * 1.2.4.1 The system shall filter the posts by the user and shows the feed as the home page.
    * 1.2.4.2 The feed shall be refreshable.
    * 1.2.4.3 The feed shall be filtered by the user.

* 1.2.5 W3C Standards
TODO: Determine which standard to implement and fill accordingly.

## 2. Non-Functional Requirements

### 2.1 Platforms

* 2.1.1 Application shall be available for both Web and Mobile platforms.
* 2.1.2 Web version of the application shall be compatible with widely used browsers. E.g. Google Chrome, Safari, Microsoft Edge, Mozilla Firefox
* 2.1.3 Mobile version shall be compatible with devices and OS versions with less then 5 years of age.

### 2.2 Privacy

* 2.2.1 The application shall protect personal and contact information with respect to [GDPR]([GDPR](https://gdpr-info.eu/)) regulations, including copyright and licensing issues.

### 2.3 Security

* 2.3.1 User authorization data shall be encrypted to ensure security.
* 2.3.2 The application shall enforce robust password protocols and assist users in generating secure passwords.

### 2.4 Performance
* 2.4.1 The application shall respond to user interactions within a maximum of 2 seconds for at least 90% of requests.
* 2.4.2 The application architecture shall be designed to accommodate an increase in user traffic by at least 100% without significant degradation in performance, which includes both horizontal and vertical scaling strategies.
* 2.4.3 Database queries shall be optimized and whole database should be normalized and designed carefully regarding the specific needs to ensure efficient data retrieval and processing. The application shall be capable of handling a large volume of concurrent database transactions without impacting response time.
* 2.4.4 The application shall implement caching mechanisms both on the backend and the frontend to reduce server load and improve response time for frequently accessed content. Cached data shall be refreshed periodically if it needs to ensure data consistency.
* 2.4.5 The application shall gracefully handle errors and exceptions to prevent downtime and maintain user experience. Error messages shall be informative, well-formatted and actionable to assist users in resolving issues efficiently.

draft made by Group 8 | prepared by Oğuz Kağnıcı and Yekta Ercul