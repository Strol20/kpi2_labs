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
    end

    subgraph PostService[Сервіс постів]
        psValidatePost[Перевірка посту]
        psValidatePhotos[Перевірка фото]
        psSendPhost[Надсилає пост на збереження]
        psSendPhoto[Надсилає фото на збереження]
    end

    subgraph PostRepository[Репозиторій постів]
        postRepoSave[Зберігає пост]
        postRepoReturnId[Повертає ід поста]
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

```