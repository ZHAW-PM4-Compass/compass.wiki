## C4 Model

The following C4 diagrams shows the architecture for the Compass app. The two diagrams System Context diagram and Container diagram were created with structurizr (https://structurizr.com/dsl)

![structurizr-SystemContext-001](https://github.com/ZHAW-PM4-Compass/compass/assets/100800711/c312b542-c34c-4ef3-959c-869a7e39155c)
![structurizr-Container-001](https://github.com/ZHAW-PM4-Compass/compass/assets/100800711/acef9d58-461a-4558-8373-e72f297b060d)

```plantuml
workspace {
    model {
        p = person "Participant" {
            description "The participant is able to track his time, mood and special incidents"
        }
        sw = person "Social Worker" {
            description "The social worker is able to control/adjust the data of the paraticipants and is able to visualize the data or generate reports"
        }
        admin = person "Admin" {
            description "The administrator is an enhancement to the social worker and has additional rights to manage the users"
        }

        compass = softwareSystem "Compass Application" {
            description "A time, mood and incident tracking application for Stadtmuur called Compass"
            webapp = container "Web Application" {
                description "Delivers the static content and the time tracking single page application"
                technology "OpenApi"
                p -> this "tracks time, mood and incidents using" "https"
                sw -> this "tracks time, mood and incidents, confirms time, views data and generates reports using" "https"
                admin -> this "additional to the Social Workers tasks, manages users and roles using" "https"
            }
            frontend = container "Single-Page Application" {
                description "Provides all Compass functionalities via the web browser"
                technology "NextJs with Tailwind"
                webapp -> this "makes API calls to" "https"
            }
            mobile = container "Mobile Application" {
                description "Provides all Compass functionalities via the mobile device"
                technology "NextJs with Tailwind"
                webapp -> this "makes API calls to" "https"
            }
            backend = container "Backend API Application" {
                description "Provides Compass functionalities via REST/https API"
                technology "Java and Spring Boot"
                frontend -> this "makes API calls to" "https"
                mobile -> this "makes API calls to" "https"
            }
            container "Database" {
                description "Stores tracked time, mood, incidents, confirmations etc."
                technology "PostgreSQL"
                tags "database"
                backend -> this "Creates, reads, updates and deletes business object" "JSON/https"
            }
        }
        auth = softwareSystem "Authorisation" {
            description "Auth0 provides authentication and authorization services for applications, making secure login and user management easier"
            tags "authorisation"
            backend -> this "makes API calls to" "https"
            this -> backend "provides token" "https"
        }
    }

    views {
        systemContext compass {
            include *
            autolayout lr
        }

        container compass {
            include *
            autolayout lr
        }

        styles {
            element "database" {
                shape Cylinder
            }
            element "authorisation" {
                background gray
            }
        }

        theme default
    }
}
```

## Documenting architecture decisions

We are following the [template](https://github.com/joelparkerhenderson/architecture-decision-record/tree/main/locales/en/templates/decision-record-template-by-michael-nygard) of [Michael Nygard - Documenting Architecture decisions](https://cognitect.com/blog/2011/11/15/documenting-architecture-decisions)

All ADR-Decisions are found as separate markdown files in [assets/](/assets)

For further reading about ADR's visit [about ADR](https://github.com/joelparkerhenderson/architecture-decision-record/tree/main)

### ADR Overview

- [001_Application Architecture](assets/001_Application%20Architecture.md)
- [002_Error Monitoring](assets/002_Error%20Monitoring.md)
- [003_Execution Environment](assets/003_Execution%20Environment.md)
- [004_Source Code Hosting](assets/004_Source%20Code%20Hosting.md)
- [005_Build and Dependency Management](assets/005_Build%20and%20Dependency%20Management.md)
- [006_Backend Technology](assets/006_Backend%20Technology.md)
- [007_Persistence Technology](assets/007_Persistence%20Technology.md)
- [008_Frontend Technology](assets/008_Frontend%20Technology.md)
- [009_Authentication Strategy](assets/009_Authentication%20Strategy.md)
- [010_Role Management](assets/010_Role%20Management.md)
