# UC-02a - Публікація допису з фотографіями
```mermaid
sequenceDiagram
    autonumber
    actor Photographer as Фотограф
    participant UI as ForumUI
    participant PostService as PostService
    participant PostRepository as PostRepository
    participant ImageStorage as ImageStorageService
    participant PhotoRepository as PhotoRepository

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
        ImageStorage-->>PostService: returnImageUrl(imageUrl)
        deactivate ImageStorage

        PostService->>PhotoRepository: savePhoto(postId, imageUrl, uploaderId)
        activate PhotoRepository
        PhotoRepository-->>PostService: photoSaved(photoId)
        deactivate PhotoRepository
    end

    PostService->>PostRepository: markPostPublished(postId)
    activate PostRepository
    PostRepository-->>PostService: postPublished(postId)
    deactivate PostRepository

    PostService-->>UI: publicationResult(postId)
    deactivate PostService
    UI-->>Photographer: showPostWithPhotos(postId)
    deactivate UI
```