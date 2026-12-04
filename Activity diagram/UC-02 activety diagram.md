```mermaid

flowchart TD

    star((Початок)) --> clientCreatePost

    subgraph Client[Клієнт]
        clientCreatePost[Створити пост]
        clientAttachPhotos[Прикріпити Фото]
        clientSubmitPost[Надіслати пост]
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

        psMarkPostPublished[Каже що пост опублікований]
        psPublishFailed[Повертає помилку публікацї]
    end

    subgraph PostRepository[Репозиторій постів]
        postRepoSave[Зберігає пост]
        postRepoReturnId[Повертає ід поста]
        postMarkPostPublished[Маркерує публікацію опублікованою]
        phostPublished[Публікує пост]
        phostDelete[Видаляє пост]

    end
    subgraph ImageStorageService[Сервіс зберігання фото]
        issPhotoSave[Зберігає фото]
        issUploadOk{"Завантаження успішне?"}
        issPhotoReturnUrl[Повертає посилання фото]
        issUploadError[Повертає повідомлення про помилку]
    end
    subgraph PhotoRepository[Сервіс зберігання фото]
        photoPhotoSave[Зберігає фото]
        photoPhotoSaved[Повертає ід фото]
    end

clientCreatePost --> clientAttachPhotos
    clientAttachPhotos --> clientSubmitPost
    clientSubmitPost -- "publishPost"--> uiPublishPost
    uiPublishPost --> psValidatePost
    psValidatePost --> psValidatePhotos
    psValidatePhotos --> psSendPhost
    psSendPhost --> postRepoSave
    postRepoSave --> postRepoReturnId
    postRepoReturnId --> psSendPhoto
    psSendPhoto --> issUploadOk

    issUploadOk -- "так" --> issPhotoSave 
    issPhotoSave --> issPhotoReturnUrl

    issPhotoReturnUrl --> psSendPhotoData
    psSendPhotoData --> photoPhotoSave
    photoPhotoSave --> photoPhotoSaved
    photoPhotoSaved --> psMarkPostPublished
    psMarkPostPublished --> postMarkPostPublished
    postMarkPostPublished --> phostPublished
    phostPublished --> uiShowPost
    uiShowPost --> finish((Кінець))


    issUploadOk -- "ні" --> issUploadError
    issUploadError --> psDeletePhost
    psDeletePhost --> phostDelete
    phostDelete-->psPublishFailed
    psPublishFailed --> uiShowErroPost

```