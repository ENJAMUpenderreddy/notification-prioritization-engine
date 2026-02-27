# System Architecture Design

## Components
- Ingestion API
- Kafka Queue
- Deduplication Service
- User Context Service
- Rule Engine
- AI Decision Engine
- Scheduler
- Notification Dispatcher
- Audit Logger

## Data Flow
[Producer Services]
        ↓
[Ingestion API]
        ↓
[Queue]
        ↓
[Deduplication]
        ↓
[User Context]
        ↓
[Rule Engine]
        ↓
[AI Decision Engine]
        ↓
[Decision Router]
