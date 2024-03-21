# 1. Declared Interest

| Team Member  | CI/CD + Infrastructure | Data model/DB | BE Software design/-architecture & API  | BE Implementation + Testing  | UI/UX Design  | FE Software design/-architecture  | FE Implementation + Testing  |
|---|---|---|---|---|---|---|---|
| Till Cadow  | ✅  | ✅  | ✅  |  ✅ |   |   |   |
| Dario Brunner |  ✅ |   | ✅  |   |   |  ✅ |   |
| Noah Baumgartner |   |   |   | ✅ |  ✅ | ✅  | ✅  |
| Jason Weber  |   |   |   |   | ✅  |   | ✅  |
| Noe Zimmermann  | ✅  |   |   |   | ✅  | ✅  |  ✅ |
| Timo Sigrist  | ✅  |   |   |   | ✅  | ✅  | ✅  |
| Cyrill Berger  | ✅  | ✅  |  ✅ | ✅  |   |   |   |
| Karim Elhayawan  |✅ | ✅  | ✅  |  ✅ |   |   |   |

# 2. Branching Model

Open including
- branch naming convention e.g.: Branch names follow the convention: "{issue title lower case and underscore separated}" (E.g "implement_main_class")

# 3. General Coding Style Guide

- No abbreviations
- DRY - principal
- Code and JavaDoc are held in English
- Git commit messages are appended with an issue key and are imperative (E.g. "Add unit test #2")
- We try to develop in TDD fashion whenever possible
- Unit tests follow the naming convention: "when{StateUnderTest}_expect{result}" (E.g. "whenParagraphIsEmpty_expectNoIndices")