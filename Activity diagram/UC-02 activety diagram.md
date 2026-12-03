```mermaid

flowchart TD
flowchart TD
    S((Початок)) --> A
    subgraph Client[Клієнт]
        A[Створити пост]
        A --> B[Прикріпити Фото]
        B --> C[Надіслати пост]


    end
    subgraph ForumUI[Інтерфейс]
        C-- "msg " --> D[publishPost]
    end

    subgraph PostService[Сервіс постів]
        D --> E[Перевірка посту]
        E --> F[Перевірка фото]


    end
    subgraph PostRepository[Репозіторій постів]
        F --> G[savePost]
        G --> H[postSaved]
        H-->I[uploadPhoto]

    end    
    subgraph PostService[Сервіс постів]

        I-->J[returnImageUrl]

        
    end
        
    end
```