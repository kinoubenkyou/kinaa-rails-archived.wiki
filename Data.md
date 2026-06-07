# User

- email
  - string
  - unique
- name
  - string
- password
  - string
- is_verified
  - boolean

# Organization

- code
  - string
  - unique
- name
  - string

# User In Organization

- (which user joins which organization)
- Organization ref
- User ref
- permissions
- status
  - choice
    - joined
    - requested (user requested, waiting for organization to accept)
    - invited (organization invited, waiting for user to accept)

# User In Organization - Permission

- (which user has which permission in which organization)
- User In Organization ref
- permission
  - choice
    - <from all features' permissions>

# Permission Group

- Organization ref
- code
  - string
  - unique
- name
  - string

# Permission Group - Permission

- (which permission group has which permission)
- Permission Group ref
- permission
  - choice
    - <from all features' permissions>

# Permission Group - User

- (which user added to which permission group)
- Permission Group ref
- User ref