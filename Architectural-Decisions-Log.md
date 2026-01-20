## ADR-001: Client-Side Rendering with a Monolithic Architecture

**Date**: 2026-01-15

**Status**: Accepted

### Context

The project requires building a web-based recruitment system within a limited time frame. The system must be robust, scalable enough to handle approximately 15,000 applications in a short period, and easy to maintain and extend by the company’s IT department.

The course provides three alternative architectural approaches. The group must choose one based on framework choice, rendering strategy, and architectural style. Future requirements include a mobile application for recruiters and potential extensions of functionality.

### Decision

The system is implemented using client-side rendering with a monolithic architecture, following Version 2 of the lecture material.

The backend is implemented using JavaScript with the Express framework, exposing a REST API. The frontend is implemented as a separate client-side application that communicates with the backend via HTTP. Cross-Origin Resource Sharing (CORS) is enabled to allow communication between the frontend and backend applications.

### Rationale

Client-side rendering provides a clear separation between frontend and backend, which aligns well with the planned future mobile application that can reuse the same REST API.

A monolithic architecture reduces architectural complexity compared to microservices, which is suitable given the project’s scope and time constraints.

Express is lightweight and flexible, allowing rapid development while still supporting a well-structured layered architecture.

This approach matches one of the officially supported lecture versions and has extensive example material available for guidance (without copying code).

### Consequences

**Positive consequences:**

* Clear separation of concerns between frontend and backend
* REST API can be reused by future mobile clients
* Simpler deployment and maintenance compared to microservices
* Lower cognitive load for future developers maintaining the system

**Negative consequences:**

* Requires handling CORS configuration explicitly
* Less independently scalable than a microservices architecture
* Client-side rendering may require more frontend logic compared to server-side rendering
* Overall, the benefits outweigh the drawbacks for the scope and requirements of this project.

## ADR-002: Non-Caching Database Synchronization

**Date**: 2026-01-15

**Status**: Accepted

### Context

The course provides two alternatives to database synchronization. The simpler solution is to not use cashing, which is what we chose. This means every call to a service method starts by loading domain objects from the database, and end it by storing now or updated objects.

### Decision

A non-caching database method was chosen because its easier.

### Rationale

If performance is a problem, it can be gaining with database caching and in the O/R-mapping framework

### Consequences

**Positive consequences:**

* faster and easier to design
* less prone to bugs and errors

**Negative consequences:**

* slower to use, as it has to load from database more often.

## ADR-003: Logging errors

**Date**: 2026-01-20

**Status**: Accepted

### Context

What user actions to log to the database is an important decision.

### Decision

Our application will only be logging errors

### Rationale

Its slow to log everything. Since errors are the most important those will only be logged.

### Consequences

**Positive consequences:**
* faster

**Negative consequences:**
* less debugging information

## ADR-004: Error handling - what errors should be reported to presentation
## ADR-005: Declarative transactions

**Date**: 2026-01-20

**Status**: Accepted

### Context

You can either use programmatic or declarative transactions. 

### Decision

We decided to use declarative transactions

### Rationale

Declarative transactions are much easier to use as most of the work is done automatically by simply telling the application to use transactions.

### Consequences

**Positive consequences:**
* errors are less likely to occur
* less work

**Negative consequences:**

## ADR-006: DTO's as interfaces with only get methods

**Date**: 2026-01-20

**Status**: Accepted

### Context

You can choose between DTO's as interfaces, using java.util.Map, javax.sql.rowset.CachedRowset and simply letting each DTO be a unique object.

### Decision

DTO's as interfaces was chosen

### Rationale

Javascript will be used, so java imports cant be used. DTO's as interfaces seems less messy compared to letting each DTO be a unique object.

### Consequences

**Positive consequences:**
* less DTO's

**Negative consequences:**

## ADR-007: Authentication with password and username

**Date**: 2026-01-20

**Status**: Accepted

### Context

What info is needed when logging in to the website.

### Decision

We decided that the user needs to input username and password when logging in.

### Rationale

2-factor authentication could be used but requires additional hardware or complex software installations which seems overkill for this case.

### Consequences

**Positive consequences:**
* does not require any additional hardware or complex software installations

**Negative consequences:**
* less secure