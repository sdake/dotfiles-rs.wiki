```mermaid
flowchart TD
    A[Stage 1: Initial Scan<br>${UUID}.toml] --> B[Stage 2: Size Grouping<br>${UUID}.toml]

    B -->|unique_by_size| C[Stage 3: Unique by Size<br>${UUID}.toml]
    B -->|potential_duplicate| D[Stage 4: Duplicate Groups<br>${UUID}.toml]

    D -->|Hash Processing| D

    C -->|Reference to original file| E[Stage 5: Final Storage<br>${HASH}.toml]
    D -->|Reference to original files| E

    E --> F[Stage 6: Media Catalog<br>Database]

    subgraph "Parallel Processing"
        C
        D
    end

    classDef stage1 fill:#f9d5e5,stroke:#333,stroke-width:1px
    classDef stage2 fill:#eeac99,stroke:#333,stroke-width:1px
    classDef stage3 fill:#e06377,stroke:#333,stroke-width:1px
    classDef stage4 fill:#c83349,stroke:#333,stroke-width:1px
    classDef stage5 fill:#5b9aa0,stroke:#333,stroke-width:1px
    classDef stage6 fill:#4056a1,stroke:#333,stroke-width:1px

    class A stage1
    class B stage2
    class C stage3
    class D stage4
    class E stage5
    class F stage6
```