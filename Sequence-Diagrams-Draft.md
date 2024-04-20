# Post (Create/Delete/View/Like/Bookmark)

```mermaid
sequenceDiagram
  actor User
  participant UserInterface
  participant Database

  User->>UserInterface: createPost(title, content)
  UserInterface->>Database: savePost(user_id, title, content)
  alt Success
    Database-->>UserInterface: <OK>
    UserInterface-->>User: Post created successfully.
  else Failure
    Database-->>UserInterface: <ERR_CODE>
    UserInterface-->>User: <ERR_CODE, errorMessage>
  end

  User ->>UserInterface: deletePost(post_id)
  UserInterface->>Database: deletePost(post_id)
  alt Success
   Database-->>UserInterface: <OK>
   UserInterface-->>User: Post deleted successfully.
  else Failure
   Database-->>UserInterface: <ERR_CODE>
   UserInterface-->>User: <ERR_CODE, errorMessage>
  end

  User ->>UserInterface: viewPost(post_id)
  UserInterface->>Database: viewPost(post_id)
  alt Success
   Database-->>UserInterface: <OK, content, comments>
   UserInterface-->>User: displayContent(content)
   UserInterface-->>User: displayComments(comments)
  else Failure
   Database-->>UserInterface: <ERR_CODE>
   UserInterface-->>User: <ERR_CODE, errorMessage>
  end

  User ->>UserInterface: likePost(post_id, value)
  UserInterface->>Database: likePost(user_id, post_id, value)
  alt Success
   Database-->>UserInterface: <OK, post_likes>
   UserInterface-->>User: displayPostLikes(post_id)
  else Failure
   Database-->>UserInterface: <ERR_CODE>
   UserInterface-->>User: <ERR_CODE, errorMessage>
  end

  User ->>UserInterface: bookmarkPost(post_id)
  UserInterface->>Database: bookmarkPost(user_id, post_id)
  alt Success
   Database-->>UserInterface: <OK>
   UserInterface-->>User: Bookmark added successfully.
  else Failure
   Database-->>UserInterface: <ERR_CODE>
   UserInterface-->>User: <ERR_CODE, errorMessage>
  end

```

# Comment (Create/Delete/Like)

```mermaid
sequenceDiagram
  actor User
  participant UserInterface
  participant Database

  User->>UserInterface: createComment(post_id, content)
  UserInterface->>Database: saveComment(user_id, post_id, content)
  alt Success
    Database-->>UserInterface: <OK>
    UserInterface-->>User: Comment created successfully.
  else Failure
    Database-->>UserInterface: <ERR_CODE>
    UserInterface-->>User: <ERR_CODE, errorMessage>
  end

  User->>UserInterface: deleteComment(post_id, comment_id)
  UserInterface->>Database: deleteComment(post_id, comment_id)
  alt Success
    Database-->>UserInterface: <OK>
    UserInterface-->>User: Comment deleted successfully.
  else Failure
    Database-->>UserInterface: <ERR_CODE>
    UserInterface-->>User: <ERR_CODE, errorMessage>
  end
  
  User ->>UserInterface: likeComment(post_id, comment_id, value)
  UserInterface->>Database: likeComment(user_id, post_id, comment_id, value)
  alt Success
   Database-->>UserInterface: <OK, comment_likes>
   UserInterface-->>User: displayCommentLikes(post_id, comment_id)
  else Failure
   Database-->>UserInterface: <ERR_CODE>
   UserInterface-->>User: <ERR_CODE, errorMessage>
  end
 
```