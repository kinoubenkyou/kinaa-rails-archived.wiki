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

# Organization User Link

- Organization ref
- User ref
- status
  - choice string
    - linked
    - applied (user applied, waiting for organization to accept or deny)
    - invited (organization invited, waiting for user to accept or deny)

# Role

- Organization ref
- code
  - string
  - unique
- name
  - string

# Role User Link

- Role ref
- User ref

# Role Permission

- Role ref
- permission
  - choice string
    - <from all features' permissions>
