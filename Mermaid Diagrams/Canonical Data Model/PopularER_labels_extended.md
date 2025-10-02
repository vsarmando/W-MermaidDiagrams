# Popular ER Diagram (Bidirectional Labels)

```mermaid
erDiagram
    CUSTOMER ||--o{ ACCOUNT : "owns / belongs to"
    CUSTOMER ||--o{ PAYMENT : "initiates / initiated by"
    ACCOUNT ||--o{ TRANSACTION : "has / belongs to"
    PAYMENT }o--|| PRODUCT : "relates to / linked by"
    TRANSACTION }o--|| RISK_COMPLIANCE : "monitored by / monitors"
    EMPLOYEE ||--o{ CUSTOMER : "manages / managed by"
    EMPLOYEE ||--o{ ACCOUNT : "oversees / overseen by"
    REFERENCE_DATA ||--o{ CUSTOMER : "standardizes / uses"
    REFERENCE_DATA ||--o{ ACCOUNT : "standardizes / uses"
    MARKET_DATA ||--o{ TRANSACTION : "influences / influenced by"
    MARKET_DATA ||--o{ PRODUCT : "influences / influenced by"
    SECURITY_ACCESS ||--o{ CUSTOMER : "logs / logged by"
    SECURITY_ACCESS ||--o{ EMPLOYEE : "logs / logged by"
    SECURITY_ACCESS ||--o{ TRANSACTION : "logs / logged by"

    CUSTOMER {
        string CustLoginId
        string CustPermId
        string Name
        string ContactInfo
    }

    ACCOUNT {
        string AccountId
        string AccountType
        float Balance
        string Currency
    }

    TRANSACTION {
        string TransactionId
        date Date
        float Amount
        string Type
        string Status
    }

    PRODUCT {
        string ProductId
        string ProductType
        string Terms
    }

    PAYMENT {
        string PaymentId
        float Amount
        date Date
        string Status
        string Method
    }

    RISK_COMPLIANCE {
        string RiskId
        string RiskType
        int Score
        string ComplianceStatus
    }

    EMPLOYEE {
        string EmployeeId
        string Role
        string AccessLevel
    }

    REFERENCE_DATA {
        string Code
        string Description
        string Type
    }

    MARKET_DATA {
        string MarketId
        string Source
        float Rate
        date Date
    }

    SECURITY_ACCESS {
        string SessionId
        string RqUID
        string Token
        string AuthMethod
    }
```