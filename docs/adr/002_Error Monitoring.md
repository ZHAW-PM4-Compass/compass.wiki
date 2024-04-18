# Error Monitoring

## Status

Decided

## Context

In our software development process, ensuring code quality, identifying potential issues, and maintaining consistency in coding standards are crucial aspects. 
Manual code reviews and testing processes can be time-consuming and may not catch all possible issues, especially in larger codebases or complex systems.
We use automated testing to achieve CI/CD development pipeline with automated tools and processes to improve code quality and maintainability.

## Decision

We will integrate Static Code Analysis using SonarQube/Sonar Cloud with our existing automated testing framework, encompassing Unit Testing, Integration Testing, and UI Testing.

## Consequences

- We will develop the project not on the ZHAW github, as we do not have access to github actions for the automated testing
- We will integrate Static Code Analysis using SonarQube/Sonar Cloud with our existing automated testing framework, encompassing Unit Testing, Integration Testing, and UI Testing.
- Integrating static code analysis into our CI/CD pipeline ensures that issues are identified and addressed early in the development process. This reduces the cost and effort associated with fixing issues at later stages.

