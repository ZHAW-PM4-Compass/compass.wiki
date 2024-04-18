# Application Architecture

## Status

Decided

## Context

The project's will be a web application. The architecture options therefore considered include a monolith, layered architecture, and microservices.
* Monolith: One deployment with one code base and data base
    * Pro: Easy to manage,simplicity,Re-usage of Code 
    * Con: Scalability, code bottleneck, flexibility
* Layered Architecture: 
    * Pro: Separation of concerns,flexibility and scalability, ease of deployment
    * Con: Performance overhead, increased complexity, duplication
* Microservices: 
    * Pro: Flexibility, independence, variance of technologies
    * Con: Complexity, Operative Overhead, Challenges with Network

## Decision

Opt for a Layered Architecture with two applications communicating over REST interfaces, balancing complexity and modularity. Seperating Frontend and Backend.

## Consequences

- Enables focused development on separate layers, improving maintainability.
- REST interface facilitates future expansion or integration with other services.
