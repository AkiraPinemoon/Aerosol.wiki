# Planning
## Use-Case-Diagram
![AerosolUseCaseDiagram drawio](https://github.com/user-attachments/assets/8e4b40c1-0ad1-4533-ab0e-46febf735a00)
## Entity-Relationship-Diagram
```mermaid
erDiagram
    users {
        UUID user_UUID PK
        VARCHAR user_name
        INT refresh_token_version
    }
    registration_tokens {
        VARCHAR registration_token
        DATE creation_date
    }
    checksums {
        TEXT path PK
        char hash
    }
    admin_passwords {
        VARCHAR password
        VARCHAR vault_name
    }
```

# SCRUM
## Sprint 1
Retro of sprint 1 from _05.02.2025_ to _10.02.2025_
### Liked
* effective distrubition of tasks
### Learnt
* git basics and signing commits with gpg key
### Lacked
* demonstrable minimum viable product