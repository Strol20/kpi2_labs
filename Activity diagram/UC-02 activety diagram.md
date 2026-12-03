```mermaid

flowchart TD
    S((Початок)) --> A
    subgraph Client[Клієнт]

        A["createPost"] --> B[attachPhotos]
        B --> C[submiitPost]
    end
    subgraph ForumUI[Інтерфейс]
            C --> D[publishPost]
    end

    subgraph PostService[Сервіс постів]
        D --> E[vlidatePost]
        E --> F[vlidatePhotos]
    end
```