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

## Критерії прийняття

Кожен критерій можна перевірити за артефактами репозиторію.

| № | Критерій | Як перевірити |
|---|---|---|
| AC-1 | Діаграма виконана в нотації UML component і побудована з `.puml`; закомічений рендер відповідає джерелу | Файли `component-diagram.puml`у репозиторії; рендер генерується командою `plantuml` з `.puml` |
| AC-2 | Кожен виклик на всіх діаграмах sequence має операцію в інтерфейсі або в таблиці модулів | Пройти всі sequence-виклики і знайти операцію в стовпці «Операції» |
| AC-3 | Кожна сутність ER, з якою працюють сервіси, має репозиторій або записана як поза обсягом | Звірити таблицю «Обсяг ER-сутностей» з ER-моделлю |
| AC-4 | Lollipop і socket є лише на замінюваних постачальниках (IForumApi, IImageUpload, IImageAccess); решта залежностей пунктирні | Переглянути діаграму: інтерфейсів між сервісом і репозиторієм, а також між репозиторієм і SQL немає |
| AC-5 | Кожне з'єднання за межі програми проходить через порт (HTTP in, SQL out, Image out, HTTPS out) | Переглянути діаграму: прямих ліній від внутрішніх компонентів до Forum DB та ImageStorageService немає |
| AC-6 | Кожен компонент має рядок трасування до ER, FR/UC, учасника sequence і доріжки activity | У таблиці модулів немає порожніх клітинок, крім свідомо позначеного «—» |
| AC-7 | Кожну розбіжність з попередніми моделями записано в DEFENSE-task5.md разом із виправленням (SHA) або причиною, чому її залишено | Таблиця топ-3 розбіжностей у DEFENSE-task5.md |