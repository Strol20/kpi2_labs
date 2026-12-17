```mermaid
flowchart TB
    User(["Фотограф / користувач"])

    subgraph System["Форум фотографів «system»"]
        subgraph Presentation
            UI["«component»<br/>ForumUI"]
        end
        IApi(("IForumApi"))
        subgraph Backend["API / Backend"]
            API["«component»<br/>Forum API"]
            IPost(("IPostService"))
            IComment(("ICommentService"))
            ISearch(("IPostSearch"))
            PostS["«component»<br/>PostService"]
            CommentS["«component»<br/>CommentService"]
            SearchS["«component»<br/>PostSearchService"]
            ITag(("ITagService"))
            TagS["«component»<br/>TagService"]
        end
        subgraph DataAccess["Data Access"]
            IPhotoR(("IPhotoRepository"))
            IPostR(("IPostRepository"))
            ICommentR(("ICommentRepository"))
            ILinkR(("IPostTagRepository"))
            ITagR(("ITagRepository"))
            PhotoR["«component»<br/>PhotoRepository"]
            PostR["«component»<br/>PostRepository"]
            CommentR["«component»<br/>CommentRepository"]
            LinkR["«component»<br/>PostTagRepository"]
            TagR["«component»<br/>TagRepository"]
        end
        SQL(("SQL"))
        DB[("Forum DB")]
    end

    IUpload(("IImageUpload"))
    IAccess(("IImageAccess"))
    Img["«external»<br/>ImageStorageService"]

    User --> UI

    %% пунктир = required, суцільна лінія = provided
    UI -.-> IApi
    IApi --- API
    API -.-> IPost & IComment & ISearch
    IPost --- PostS
    IComment --- CommentS
    ISearch --- SearchS
    PostS -.-> ITag
    ITag --- TagS
    PostS -.-> IPostR & IPhotoR & ILinkR
    CommentS -.-> IPostR & ICommentR
    SearchS -.-> IPostR & ITagR & ILinkR
    TagS -.-> ITagR
    IPhotoR --- PhotoR
    IPostR --- PostR
    ICommentR --- CommentR
    ILinkR --- LinkR
    ITagR --- TagR
    PhotoR & PostR & CommentR & LinkR & TagR -.-> SQL
    SQL --- DB
    PostS -.-> IUpload
    UI -.-> IAccess
    IUpload --- Img
    IAccess --- Img
```