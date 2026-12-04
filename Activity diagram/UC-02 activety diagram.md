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
    clientCreatePost --"createPost"--> clientAttachPhotos
    clientAttachPhotos --"attachPhotos"--> clientSubmitPost
    clientSubmitPost -- "submitPost"--> uiPublishPost

    uiPublishPost --"publishPost"-->fork[" "]
    fork --> psValidatePost
    fork --> psValidatePhotos
    psValidatePost --"validatePost" -->join[" "]
    psValidatePhotos -- "validatePhotos"--> join
    join--> psSendPhost

    psSendPhost --"savePost"--> postRepoSave
    postRepoSave --> postRepoReturnId
    postRepoReturnId --> psSendPhoto

    psSendPhoto --> issUploadOk
    issUploadOk -- "так" --> issPhotoSave 
    issPhotoSave --> issPhotoReturnUrl
    issPhotoReturnUrl --> psSendPhotoData

    psSendPhotoData --> photoPhotoSave
    photoPhotoSave --> photoPhotoSaved
    photoPhotoSaved --> psUploadPhoto

    psUploadPhoto -- "так" --> psSendPhoto

    psUploadPhoto -- "ні" --> psMarkPostPublished
    psMarkPostPublished --> postMarkPostPublished
    postMarkPostPublished --> phostPublished
    phostPublished --> uiShowPost
    uiShowPost --> finish((Кінець))


    issUploadOk -- "ні" --> issUploadError
    issUploadError --> psDeletePhost
    psDeletePhost --> phostDelete
    phostDelete-->psPublishFailed
    psPublishFailed --> uiShowErroPost
    uiShowErroPost--> finish((Кінець))

```