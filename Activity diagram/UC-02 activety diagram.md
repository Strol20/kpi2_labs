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
    end

    subgraph PostService[Сервіс постів]
        psValidatePost[Перевірка посту]
        psValidatePhotos[Перевірка фото]
        psSendPhost[Надсилає пост на збереження]
        psSendPhoto[Надсилає фото на збереження]
        psMarkPostPublished[Каже що пост опублікований]
        psPublicationResult[Повертає результат публікації]
    end

    subgraph PostRepository[Репозиторій постів]
        postRepoSave[Зберігає пост]
        postRepoReturnId[Повертає ід поста]
        postMarkPostPublished[Маркерує публікацію опублікованою]
        phostPublished[Публікує пост]

    end
    subgraph ImageStorageService[Сервіс зберігання фото]
        issPhotoSave[Зберігає фото]
        issPhotoReturnUrl[Повертає посилання фото]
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
    psSendPhoto --> issPhotoSave
    issPhotoSave --> issPhotoReturnUrl
    issPhotoReturnUrl --> psMarkPostPublished
    psMarkPostPublished --> postMarkPostPublished
    postMarkPostPublished --> phostPublished
    phostPublished --> uiShowPost
    uiShowPost --> finish((Кінець))

```