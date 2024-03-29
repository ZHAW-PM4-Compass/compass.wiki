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
We use a combination of a Trunk-Based and Feature-Branching Workflow as our Branching-Model with a protected main-Branch. Any changes that are to be merged into main require an approved pull request. Merged branches are then deleted so as to discourage branch reuse and keep branch amount manageable. 

![](https://wac-cdn.atlassian.com/dam/jcr:9b77665b-ee56-4e8c-a5f1-33388bcc9f93/cicd-basic-workflow.png?cdnVersion=270)

- branch naming convention e.g.: Branch names follow the convention: "{feat|fix}/{short-description}" (E.g "feat/time-tracking")

Successful pull requests are merged into main and pushed to the staging environment and release tags are pushed to the production environment. 

# 3. General Coding Style Guide

- No abbreviations
- DRY - principal
- Code and JavaDoc are held in English
- Git commit messages are appended with an issue key and are imperative (E.g. "Add unit test #2")
- We try to develop in TDD fashion whenever possible
- Unit tests follow the naming convention: "when{StateUnderTest}_expect{result}" (E.g. "whenParagraphIsEmpty_expectNoIndices")