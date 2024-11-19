```mermaid
graph TD
    A[User Interface] -->|Queries| B[Query Processor]
    B -->|SQL Queries| C[Parser]
    C -->|Parsed Query| D[Query Optimizer]
    D -->|Optimized Query Plan| E[Execution Engine]
    E -->|Execution Plan| F[Storage Manager]
    F -->|Data Requests| G[Buffer Manager]
    G -->|Disk I/O| H[Disk Storage]
    F -->|Metadata Requests| I[Metadata Manager]
    I --> J[System Catalog]
```