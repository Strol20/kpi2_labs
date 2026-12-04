```mermaid

flowchart TD

    subgraph Client[Клієнт]
        clientCreatePost[Створити пост]
        clientAttachPhotos[Прикріпити Фото]
        clientSubmitPost[Надіслати пост]
        clientShowPost[Переглядає пост із фото]
        clientShowError[Бачить помилку публікації]
    end

    subgraph ForumUI[Інтерфейс]
        uiPublishPost[Публікація поста]
        uiShowPost[Відображає пост] 
        uiShowErroPost[Відображає помилку публікації посту] 
    end

    subgraph PostService[Сервіс постів]
        psValidatePost[Перевірка посту]
        psValidatePhotos[Перевірка фото]
        psSendPhost[Надсилає пост на збереження]    
        psSendPhoto[Надсилає фото на збереження]
        psSendPhotoData[Надсилає метадані фото на збереження]

        psDeletePhost[Просить видалити пост]

        psUploadPhoto{"Ще є незавантажені фото?"}

        psMarkPostPublished[Каже що пост опублікований]
        psReturnResult[Повертає результат публікації]
        psPublishFailed[Повертає помилку публікації]
    end

    subgraph PostRepository[Репозиторій постів]
        postRepoSave[Зберігає пост]
        postRepoReturnId[Повертає ід поста]
        postMarkPostPublished[Маркерує публікацію опублікованою]
        phostPublished[Публікує пост]
        phostDelete[Видаляє пост]
        postRepoDeleted[Підтвердження видалення]
    end

    subgraph ImageStorageService[Сервіс зберігання фото]
        issPhotoSave[Зберігає фото]
        issUploadOk{"Завантаження успішне?"}
        issPhotoReturnUrl[Повертає посилання фото]
        issUploadError[Повертає повідомлення про помилку]
    end

    subgraph PhotoRepository[Репозиторій фото]
        photoPhotoSave[Зберігає фото]
        photoPhotoSaved[Повертає ід фото]
    end

    star((Початок)) --> clientCreatePost
    clientCreatePost --"createPost(title)"--> clientAttachPhotos
    clientAttachPhotos --"attachPhotos(photos)"--> clientSubmitPost
    clientSubmitPost --"submitPost()"--> uiPublishPost

    uiPublishPost --"publishPost(postData, photos)"--> fork[" "]
    fork --> psValidatePost
    fork --> psValidatePhotos
    psValidatePost --"validatePost(postData)"--> join[" "]
    psValidatePhotos --"validatePhotos(photos)"--> join
    join --> psSendPhost

    psSendPhost --"savePost(postData)"--> postRepoSave
    postRepoSave --"postSaved(postId)"--> postRepoReturnId
    postRepoReturnId --> psSendPhoto

    
    psSendPhoto --"uploadPhoto(photoFile)"--> issPhotoSave 
    issPhotoSave  --> issUploadOk
    issUploadOk --"так" --> issPhotoReturnUrl
    issPhotoReturnUrl --"returnImageUrl(imageUrl)" --> psSendPhotoData

    psSendPhotoData --"savePhoto(postId, imageUrl, uploaderId)"--> photoPhotoSave
    photoPhotoSave --"photoSaved(photoId)"--> photoPhotoSaved
    photoPhotoSaved --> psUploadPhoto

    psUploadPhoto --"так"--> psSendPhoto

    psUploadPhoto --"ні"--> psMarkPostPublished
    psMarkPostPublished --"markPostPublished(postId)"--> postMarkPostPublished
    postMarkPostPublished --"postPublished(postId)"--> phostPublished
    phostPublished --> psReturnResult
    psReturnResult --"publicationResult(postId)"--> uiShowPost
    uiShowPost --"showPostWithPhotos(postId)"--> clientShowPost
    clientShowPost --> finish((Кінець))

    issUploadOk --"ні"--> issUploadError
    issUploadError --"uploadFailed(error)"--> psDeletePhost
    psDeletePhost --"deletePost(postId)"--> phostDelete
    phostDelete --"postDeleted(postId)"--> postRepoDeleted
    postRepoDeleted --> psPublishFailed
    psPublishFailed --"publishFailed(error)"--> uiShowErroPost
    uiShowErroPost --"showPhotoError(error)"--> clientShowError
    clientShowError --> finish((Кінець))
```