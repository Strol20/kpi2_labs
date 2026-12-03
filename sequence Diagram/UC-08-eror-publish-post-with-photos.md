# UC-08 - Відхилення публікації, якщо фотографію не вдалося зберегти
```mermaid
sequenceDiagram
    autonumber
    actor Photographer as Фотограф
    participant UI as ForumUI
    participant PostService as PostService
    participant PostRepository as PostRepository
    participant ImageStorage as ImageStorageService

    Photographer->>UI: createPost("Захід сонця")
    Photographer->>UI: attachPhotos(["sunset-1.jpg", "sunset-2.jpg"])
    Photographer->>UI: submitPost()
    activate UI
    UI->>PostService: publishPost(postData, photos)
    activate PostService
    PostService->>PostService: validatePost(postData)
    PostService->>PostService: validatePhotos(photos)

    PostService->>PostRepository: savePost(postData)
    activate PostRepository
    PostRepository-->>PostService: postSaved(postId)
    deactivate PostRepository

    loop Для кожної прикріпленої фотографії
        PostService->>ImageStorage: uploadPhoto(photoFile)
        activate ImageStorage
        ImageStorage-->>PostService: uploadFailed(error)
        deactivate ImageStorage
        break Помилка збереження фотографії
            PostService->>PostRepository: deletePost(postId)
            activate PostRepository
            PostRepository-->>PostService: postDeleted(postId)
            deactivate PostRepository
        end
    end

    PostService-->>UI: publishFailed(error)
    deactivate PostService
    UI-->>Photographer: showPhotoError(error)
    deactivate UI
```