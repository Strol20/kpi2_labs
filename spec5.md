# Архітектура форума фотографів

## Межа системи
**Усередині:** ForumUI, Forum API, сервіси, репозиторії, Forum DB.
**Зовні:** фотограф / користувач, ImageStorageService.

## Модулі та інтерфейси

| Компонент | Шар | Операції | Потреби |
|---|---|---|---|
| ForumUI | UI | вебінтерфейс для користувача | IForumApi, IImageAccess |
| Forum API | API | IForumApi (фасад операцій трьох сервісів) | IPostService, IPostSearch, ICommentService |
| PostService | Сервіси | IPostService: publishPost, getPost | IPostRepository, IPhotoRepository, IPostTagRepository, ITagService, IImageUpload |
| PostSearchService | Сервіси | IPostSearch: findPostsByTag | ITagRepository, IPostTagRepository, IPostRepository |
| CommentService | Сервіси | ICommentService: addComment, getComments | ICommentRepository, IPostRepository |
| TagService | Сервіси | ITagService: getOrCreateTag | ITagRepository |
| PostRepository | Data Access | IPostRepository: savePost, findPostById, findPublishedPostsByIds, markPostPublished, deletePost | SQL |
| PhotoRepository | Data Access | IPhotoRepository: savePhoto, findPhotosByPostId | SQL |
| CommentRepository | Data Access | ICommentRepository: saveComment, findCommentsByPostId | SQL |
| TagRepository | Data Access | ITagRepository: findTagByName, saveTag | SQL |
| PostTagRepository | Data Access | IPostTagRepository: linkTagToPost, findPostIdsByTagId | SQL |
| Forum DB | БД | SQL | - |

## Зовнішні інтеграції

| Інтеграція | Статус | Підстава |
|---|---|---|
| ImageStorageService (IImageUpload це uploadPhoto; IImageAccess це доступ за image_url) | Є | FR-3, FR-4 |
| OAuth / Identity | Немає | Коли будуть вимоги акаунтів |
| SMS / Email | Немає | Коли будуть вимоги акаунтів та сповіщень |
| Payment | Немає | Буде продумано в дальньому розвитку проекта після успішного старту |

