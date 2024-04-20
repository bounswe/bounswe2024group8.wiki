# Post (Create/Delete/View/Like)

```mermaid
sequenceDiagram
  actor User
  participant UserInterface
  participant Database

  User->>UserInterface: createPost(title, content)
  UserInterface->>Database: post(user_id, title, content)
  alt Success
    Database-->>UserInterface: Success.
    UserInterface-->>User: Post created successfully.
  else Failure
    Database-->>UserInterface: <ERR_CODE>
    UserInterface-->>User: <ERR_CODE, errorMessage>
  end

  User ->>UserInterface: deletePost(post_id)
  UserInterface->>Database: deletePost(post_id)
  alt Success
   Database-->>UserInterface: Success.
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
   UserInterface-->>User: Post liked successfully.
  else Failure
   Database-->>UserInterface: <ERR_CODE>
   UserInterface-->>User: <ERR_CODE, errorMessage>
  end

```

