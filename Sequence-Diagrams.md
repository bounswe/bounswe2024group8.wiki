# Post

## Create/Delete Post
```mermaid
sequenceDiagram
  actor User
  participant UserInterface
  participant Database

  User->>UserInterface: createPost(title, content)
  UserInterface->>Database: post(userID, title, content)
  alt Success
    Database-->>UserInterface: Success.
    UserInterface-->>User: Post created successfully.
  else Failure
    Database-->>UserInterface: <ERR_CODE>
    UserInterface-->>User: <ERR_CODE, errorMessage>
  end

  User ->>UserInterface: deletePost(postID)
  UserInterface->>Database: deletePost(postID)
  alt Success
   Database-->>UserInterface: Success.
   UserInterface-->>User: Post deleted successfully.
  else Failure
   Database-->>UserInterface: <ERR_CODE>
   UserInterface-->>User: <ERR_CODE, errorMessage>
  end

```

