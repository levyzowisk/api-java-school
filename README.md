### 📊 Modelagem do Banco de Dados

```mermaid
erDiagram
    USERS ||--o{ CLASS_SCHEDULES : "teaches"
    USERS ||--o{ ENROLLMENTS : "attends"
    COURSES ||--o{ COURSE_LEVELS : "contains"
    COURSE_LEVELS ||--o{ CURRICULUM_UNITS : "has"
    CURRICULUM_UNITS ||--o{ CLASS_SCHEDULES : "is_the_subject_of"
    CLASS_TYPES ||--o{ CLASS_SCHEDULES : "categorizes"
    CLASS_SCHEDULES ||--o{ ENROLLMENTS : "has_participants"

    USERS {
        uuid id PK
        string name
        string email UK
        string password_hash
        string role "STUDENT, TEACHER, ADMIN"
        timestamp deleted_at
    }

    COURSES {
        int id PK
        string name
    }

    COURSE_LEVELS {
        int id PK
        int course_id FK
        string name
        int level_order
    }

    CURRICULUM_UNITS {
        uuid id PK
        int level_id FK
        string title
    }

    CLASS_TYPES {
        int id PK
        string name
        boolean is_special
        int min_level_required FK
    }

    CLASS_SCHEDULES {
        uuid id PK
        int class_type_id FK
        uuid unit_id FK
        uuid teacher_id FK
        timestamp start_time
        timestamp end_time
        string meeting_url
        int capacity
        string status
    }

    ENROLLMENTS {
        uuid id PK
        uuid student_id FK
        uuid schedule_id FK
        timestamp enrolled_at
    }