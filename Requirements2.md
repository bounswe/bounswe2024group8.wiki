
Glosarry (edit aşamasında)
user: member olan kullanıcı

## 1. Functional Requirements:

### 1.1 User Requirements

* 1.1.1 Registration and Login

    * 1.1.1.1 Guests shall be able to:
        * 1.1.1.1.1 Register using their unique e-mail address, unique username, password and the team which they support to become a member.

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
        * 1.1.2.2.1 Change the team they support.
        * 1.1.2.2.2 Change their e-mail address.

* 1.1.3 Communities (See "1.2.1 Communities")

    * 1.1.3.1 Users shall be able to subscribe or unsubscribe to any community.
    * 1.1.3.1 Users shall be able to create posts or interact with posts only in the community of the team they support. (See "1.1.4 Posts")

* 1.1.4 Posts 

    * 1.1.4.1 Users shall be able to create posts only on the community of the team they support.
    * 1.1.4.2 Posts shall be able to have at most 250 characters and a single image with a size limit of 25MB. !!!
    * 1.1.4.3 Users shall be able to add tags to their own posts.
    * 1.1.4.4 Users shall be able to bookmark a post.
    * 1.1.4.5 If a post is in the users' team's community users shall be able to:
        * 1.1.4.5.1 Like or dislike a post.
        * 1.1.4.5.2 Write a comment to a post. (See "1.1.5 Comments")
    * 1.1.4.6 Users shall be able to tag other users in the post.

* 1.1.5 Comments

    * 1.1.5.1 Users shall be able to write comments to the posts in the community of the team they support.
    * 1.1.5.2 Comments shall contain at most 250 characters. !!!
    * 1.1.5.2 Users shall be able to tag other users in the comment.
    * 1.1.5.2 Users shall be able to reply a comment with their comment.

### 1.2 System Requirements

* 1.2.1 Communities

    * 1.2.1.1 Each team in Süper Lig shall have a community of their own.
    * 1.2.1.2 Communities shall not be deleted or created by users.
    * 1.2.1.3 Users shall be automatically be subscribed to the community of the team they support.

* 1.2.2 Posts

    * 1.2.2.1 Posts shall have a title.
    * 1.2.2.2 Posts shall contain at most 250 characters.
    * 1.2.2.3 Posts shall optionally contain an image with a size limit of 25MB.
    * 1.2.2.4 Posts shall have tags.
    * 1.2.2.5 One of the tags shall be the community in which the post is posted.
    * 1.2.2.6 