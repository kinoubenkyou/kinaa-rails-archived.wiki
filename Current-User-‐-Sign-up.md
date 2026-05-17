# Flow

```mermaid
graph TD
    A[Show sign up form] --> B{Submit sign up form}
    B -- Success --> C1[Send email for email verification]
    B -- Invalid inputs --> C2[Show form with errors]
    C1 --> D[Show notice for email verification]
    D --> E1[Show email verification form]
    E2[Show email verification form] --> F{Submit email verification form}
    F -- Success --> G1[Show notice for successful email verification]
    F -- Incorrect code --> G2[Show form with error]
    F -- Code expired --> G2
```

# Authorization

- User: false
- Organization: false
- Permissions: none