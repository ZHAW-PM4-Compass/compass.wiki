## C4 Model

The following C4 diagrams shows the architecture for the Compass app. The two diagrams System Context diagram and Container diagram were created with structurizr (https://structurizr.com/dsl)

![structurizr-SystemContext-001](https://github.com/ZHAW-PM4-Compass/compass/assets/100800711/f9049964-d640-497b-b7cf-83e88c456d80)

![structurizr-Container-001](https://github.com/ZHAW-PM4-Compass/compass/assets/100800711/640a6f1f-2d1f-4993-960f-a7876887a9b1)

```plantuml
workspace {

    model {
        p = person "Participant"
        sw = person "Social Worker"
        admin = person "Admin"
        
        compass = softwareSystem "Compass Application" {
            frontend = container "Compass Frontend" {
                p -> this "tracks time, mood and incidents"
                sw -> this "tracks time, mood and incidents, confirms time, views data and generates reports"
                admin -> this "manages users and roles"
            }
            backend = container "Compass Backend" {
                frontend -> this "Verifies and calls backend"
            }
            container "Database" {
                backend -> this "Creates, reads, updates and deletes business object"
            }
        }
        auth = softwareSystem "Authorisation" {
            frontend -> this "authorises user"
            this -> backend "provides token"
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

        theme default
    }

}
```

## Documenting architecture decisions

We are following the [template](https://github.com/joelparkerhenderson/architecture-decision-record/tree/main/locales/en/templates/decision-record-template-by-michael-nygard) of [Michael Nygard - Documenting Architecture decisions](https://cognitect.com/blog/2011/11/15/documenting-architecture-decisions)

All ADR-Decisions are found as separate markdown files in [assets/](/assets)

For further reading about ADR's visit [about ADR](https://github.com/joelparkerhenderson/architecture-decision-record/tree/main)

### ADR Overview


* [001_Application Architecture](assets/001_Application%20Architecture.md)
* [002_Error Monitoring](assets/002_Error%20Monitoring.md)
* [003_Execution Environment](assets/003_Execution%20Environment.md)
* [004_Source Code Hosting](assets/004_Source%20Code%20Hosting.md)
* [005_Build and Dependency Management](assets/005_Build%20and%20Dependency%20Management.md)
* [006_Backend Technology](assets/006_Backend%20Technology.md)
* [007_Persistence Technology](assets/007_Persistence%20Technology.md)
* [008_Frontend Technology](assets/008_Frontend%20Technology.md)
* [009_Authentication Strategy](assets/009_Authentication%20Strategy.md)


