# Planning
## Use-Case-Diagram
![AerosolUseCaseDiagram drawio](https://github.com/user-attachments/assets/ad521565-374a-494d-9abe-0bd301577cb0)

## Entity-Relations-Diagram
```mermaid
erDiagram
    USER {
        uuid userID PK
        string userName
        int refreshTokenVersion
    }
    REGISTRATION-TOKEN {
        uuid ID
    }
    CHECKSUM {
        char hash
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