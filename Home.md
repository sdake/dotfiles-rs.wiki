```mermaid
flowchart TD
    A[Stage 1: Initial Scan<br>${UUID}.toml] --> B[Stage 2: Size Grouping<br>${UUID}.toml]

    B -->|unique_by_size| C[Stage 3: Unique by Size<br>${UUID}.toml]
    B -->|potential_duplicate| D[Stage 4: Deduplicated<br>${UUID}.toml]

    D -->|Hash Processing| D

    C -->|File with known size| E[Stage 5: Final Storage<br>${HASH}.toml]
    D -->|Unique content with hash| E

    subgraph "Parallel Processing"
        C
        D
    end

    classDef stage1 fill:#f9d5e5,stroke:#333,stroke-width:1px
    classDef stage2 fill:#eeac99,stroke:#333,stroke-width:1px
    classDef stage3 fill:#e06377,stroke:#333,stroke-width:1px
    classDef stage4 fill:#c83349,stroke:#333,stroke-width:1px
    classDef stage5 fill:#5b9aa0,stroke:#333,stroke-width:1px

    class A stage1
    class B stage2
    class C stage3
    class D stage4
    class E stage5
```