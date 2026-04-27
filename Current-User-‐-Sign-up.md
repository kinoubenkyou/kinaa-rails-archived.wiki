# Flow

```mermaid
graph TD
    A[Show sign up form] --> B{Submit sign up form}
    B -- Success --> C1[Send email for email verification]
    B -- Fail --> C2[Show sign up form with errors]
    C1 --> D[Show notice for email verification]
    C2 --> B
    D --> E{Time limit for verification form}
    E -- Within --> F1[Show email verification form]
    E -- Over --> F2[Delete user]
    F1 --> G{Submit email verification form}
    G -- Success --> H1[Show notice for successful email verification]
    G -- Fail --> H2[Show email verification form with error]
    H2 --> G
```

# Authorization

- User: false
- Organization: false
- Permissions: none