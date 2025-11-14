# C4 Component Diagram for WorkflowCore

```mermaid
graph TB
    subgraph "WorkflowCore System"
        subgraph "Core Components"
            WH[Workflow Host]
            WE[Workflow Engine]
            WR[Workflow Registry]
            WC[Workflow Controller]
            EQ[Event Queue]
        end
        
        subgraph "Execution Layer"
            EX[Executor]
            EP[Execution Pointer Manager]
            ES[Error Handler]
            SM[Step Middleware]
        end
        
        subgraph "Persistence Abstraction"
            PP[IPersistenceProvider]
            IWR[IWorkflowRepository]
            IER[IEventRepository]
            ISR[ISubscriptionRepository]
        end
        
        subgraph "Persistence Implementations"
            MEM[Memory Provider]
            SQL[SQL Server Provider]
            PG[PostgreSQL Provider]
            MONGO[MongoDB Provider]
            REDIS[Redis Provider]
        end
        
        subgraph "Queue Abstraction"
            IQ[IQueueProvider]
        end
        
        subgraph "Locking"
            DL[IDistributedLockProvider]
        end
        
        subgraph "External Event System"
            EPM[Event Publisher]
            ESM[Event Subscriber]
            EQM[Event Queue Manager]
        end
    end
    
    subgraph "External Systems"
        APP[Application/Client]
        DB[(Database - PostgreSQL/SQL/MongoDB)]
        CACHE[(Redis Cache)]
        MQ[Message Queue]
    end
    
    APP -->|Start/Stop Workflows| WH
    APP -->|Register Workflows| WR
    APP -->|Publish Events| EPM
    
    WH -->|Manages| WE
    WH -->|Uses| PP
    WH -->|Uses| IQ
    WH -->|Uses| DL
    
    WE -->|Executes| EX
    WE -->|Controls| WC
    WE -->|Manages| EP
    WE -->|Handles Errors| ES
    
    EX -->|Uses| SM
    
    WC -->|Reads/Writes| PP
    EP -->|Persists State| PP
    
    EPM -->|Stores Events| PP
    ESM -->|Retrieves Events| PP
    EQM -->|Queues Events| IQ
    
    PP -.->|Implements| IWR
    PP -.->|Implements| IER
    PP -.->|Implements| ISR
    
    MEM -.->|Implements| PP
    SQL -.->|Implements| PP
    PG -.->|Implements| PP
    MONGO -.->|Implements| PP
    REDIS -.->|Implements| PP
    
    PG -->|Persists to| DB
    SQL -->|Persists to| DB
    MONGO -->|Persists to| DB
    REDIS -->|Caches in| CACHE
    
    IQ -->|Queue Operations| MQ
    DL -->|Distributed Locks| CACHE

    classDef core fill:#4A90E2,stroke:#2E5C8A,color:#fff
    classDef persistence fill:#50C878,stroke:#2E7D4E,color:#fff
    classDef external fill:#F5A623,stroke:#C17D11,color:#fff
    
    class WH,WE,WR,WC,EQ core
    class PP,IWR,IER,ISR,MEM,SQL,PG,MONGO,REDIS persistence
    class APP,DB,CACHE,MQ external
    ```
