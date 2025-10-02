```mermaid
 erDiagram
    CUSTOMER ||--o{ ACCOUNT : owns
    CUSTOMER ||--o{ PAYMENT : initiates
    ACCOUNT ||--o{ TRANSACTION : has
    PAYMENT }o--|| PRODUCT : relates_to
    TRANSACTION }o--|| RISK_COMPLIANCE : monitored_by
    EMPLOYEE ||--o{ CUSTOMER : manages
    EMPLOYEE ||--o{ ACCOUNT : oversees
    REFERENCE_DATA ||--o{ CUSTOMER : standardizes
    REFERENCE_DATA ||--o{ ACCOUNT : standardizes
    MARKET_DATA ||--o{ TRANSACTION : influences
    MARKET_DATA ||--o{ PRODUCT : influences
    SECURITY_ACCESS ||--o{ CUSTOMER : logs
    SECURITY_ACCESS ||--o{ EMPLOYEE : logs
    SECURITY_ACCESS ||--o{ TRANSACTION : logs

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