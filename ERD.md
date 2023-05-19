아래의 내용은 단순한 샘플일 뿐 확정된 것이 아닙니다. 추후 상의에 따라 ERD가 변경될 수 있습니다.

# ERD
```mermaid
erDiagram
    USER ||--|{ ACCOUNT : has
    USER ||--|{ TRANSACTION : makes
    ACCOUNT ||--|| TRANSACTION : sends
    ACCOUNT ||..|| TRANSACTION : receives
    USER {
        int id
        string username
        string password
    }
    ACCOUNT {
        int id
        int userId
        float balance
    }
    TRANSACTION {
        int id
        int senderId
        int receiverId
        float amount
        date date
    }
```