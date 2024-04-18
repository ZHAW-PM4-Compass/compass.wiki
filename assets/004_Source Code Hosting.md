# Source Code Hosting

## Status: Decided

## Context:
In the development of the  project, we need to choose a source code hosting platform to store and manage our project's codebase. Several options were considered, including GitHub, GitLab, Bitbucket, and self-hosted solutions. Each option offered its own set of features, integrations, and accessibility considerations.

## Decision:
We have decided to use GitHub as the source code hosting platform for the project. This decision was primarily based on the availability of GitHub Actions for continuous integration and deployment (CI/CD) workflows.
 Additionally, while the Zhaw's GitHub instance was considered, it was determined that access to GitHub Actions would not be available on that instance, leading us to choose the public GitHub platform instead.

## Consequences:
* Integration with GitHub Actions: By choosing GitHub, we gain access to GitHub Actions, a powerful CI/CD platform that allows us to automate build, test, and deployment processes directly from our GitHub repository.
* Community and Collaboration: GitHub is widely used by developers and organizations worldwide, providing a familiar and collaborative environment for team members to contribute, review code, and manage project tas*Public Repository:** Opting for the public GitHub platform means our project's code will be publicly accessible unless we choose to pay for private repositories. While this may not be suitable for all projects, it aligns with the open-source nature of many software development projects and encourages transparency and community involvement.
* Access to Additional GitHub Features: In addition to GitHub Actions, GitHub offers a range of features and integrations such as issue tracking, pull requests, code reviews, and project boards, which can enhance our development workflow and project management capabilities.

