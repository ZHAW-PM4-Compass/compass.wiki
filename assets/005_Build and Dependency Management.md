# Build and Dependency Management 

## Status: 

Accepted

## Context:
In the development of the project, we need to select a suitable build and dependency management tool to streamline the build process, manage project dependencies, and automate repetitive tasks. Several options are available, including Gradle, Maven, and Ant. The decision should consider factors such as ease of use, extensibility, performance, community support, and compatibility with the project's requirements.

## Decision:
We have decided to use Gradle as the build and dependency management tool for the project.

## Consequences:

* Gradle's declarative syntax and intuitive configuration make it easy for developers to define build tasks and manage project dependencies.

* Gradle's plugin system allows us to extend and customize the build process with additional functionality as needed.

* Gradle is compatible with a wide range of project types and technologies, ensuring that it can support the ZHAW project's requirements now and in the future.


