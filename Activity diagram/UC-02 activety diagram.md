```mermaid

flowchart TD
    S((Початок)) --> A
    subgraph Client[Клієнт]

        A["createPost"] --> B[attachPhotos]
        B --> C[submiitPost]
    end
```