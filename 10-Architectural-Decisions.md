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