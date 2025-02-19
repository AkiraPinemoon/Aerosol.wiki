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
    admins {
        VARCHAR password
        TEXT vault_name
    }
```
# API Specs
[Swagger Editor of Specs from main Branch](https://editor-next.swagger.io/?raw=https%3A%2F%2Fraw.githubusercontent.com%2FAkiraPinemoon%2FAerosol%2Frefs%2Fheads%2Fmain%2Fopenapi3_1.yaml)

# SCRUM
## Sprint 1
Retro of sprint 1 from _05.02.2025_ to _10.02.2025_
### Liked
* effective distrubition of tasks
* communication in the team
* educating each other on topics
* Obsidian API
### Learnt
* git basics and signing commits with gpg key
* queries in sql, sqlite, sqlite3
* async functions
* typing in typescript
* Obsidian plugins
* Swagger
* js web framework
### Lacked
* demonstrable minimum viable product (comment: finished later that day)
* git that just works

## Sprint 2
Retro of sprint 1 from _11.02.2025_ to _13.02.2025_
### Liked
* feature branches
* troubleshooting
### Learnt
* regex
* routing with express
* differences between hashing algorithms
* bugfixing
### Lacked
* clearity in using different self-build modules in the backend


## Sprint 3
Retro of sprint 1 from _14.02.2025_ to _19.02.2025_
### Liked
* communication in team
* fast reviewing of pull requests
* code reviews
* time for refactoring
### Learnt
* versioning is difficult
### Lacked
* bug in production could have been avoided with better testing