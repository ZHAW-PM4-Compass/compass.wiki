The following C4 diagrams shows the architecture for the Compass app. The two diagrams System Context diagram and Container diagram were created with structurizr (https://structurizr.com/dsl)

![structurizr-SystemContext-001](https://github.com/ZHAW-PM4-Compass/compass/assets/100800711/44b32477-d525-467f-891f-e7b40e926a1c)

![structurizr-Container-001](https://github.com/ZHAW-PM4-Compass/compass/assets/100800711/e3a548b4-25f7-432c-b012-373ee1ce3c25)

```plantuml
workspace {

    model {
        p = person "Participant"
        sw = person "Social Worker"
        admin = person "Admin"
        compassFrontend = softwareSystem "Compass Application" {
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
    }

    views {
        systemContext compassFrontend {
            include *
            autolayout lr
        }

        container compassFrontend {
            include *
            autolayout lr
        }

        theme default
    }

}
```