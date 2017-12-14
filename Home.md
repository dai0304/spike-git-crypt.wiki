Welcome to the spike-git-crypt wiki!

```uml
@startuml

node barista


node shoebill
shoebill --> barista

node goose
goose --> barista

node serin
serin --> goose
serin --> barista
serin --> shoebill


@enduml
```