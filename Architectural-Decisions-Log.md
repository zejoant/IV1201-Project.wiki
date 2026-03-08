## ADR-001: Client-Side Rendering with a Monolithic Architecture

**Date**: 2026-01-15

**Status**: Accepted

### Context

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

## ADR-002: Non-Caching Database Synchronization Strategy

**Date**: 2026-01-15

**Status**: Accepted

### Context

The course presents two alternative approaches for synchronizing domain objects with the database: using caching mechanisms or performing direct database access for each service operation. The system is expected to be correct, easy to maintain, and implemented within a limited time frame.

### Decision

The system uses a non-caching database synchronization strategy, meaning that each service method loads the required domain objects from the database at the beginning of the operation and persists new or updated objects at the end.

### Rationale

Avoiding caching significantly simplifies the system design and reduces the risk of consistency-related bugs. Given the expected workload and project scope, direct database access provides sufficient performance while making the system easier to reason about, test, and maintain. If performance becomes an issue in the future, caching can be introduced at the database or O/R mapping level without major architectural changes.

### Consequences

**Positive consequences:**

* Simpler and more predictable system behavior
* Reduced risk of stale or inconsistent data
* Easier to design, implement, and debug

**Negative consequences:**

* Increased number of database accesses
* Potentially lower performance compared to a caching solution under very high load

## ADR-003: Error-Focused Logging Strategy

**Date**: 2026-01-20

**Status**: Accepted

### Context

The system is required to log main events, but excessive logging can negatively impact performance, especially during peak load when up to 15,000 applications may be submitted in a short time. The system must balance observability with performance and simplicity.

### Decision

The application will log errors, security related or exceptional events , rather than logging all user actions or normal system operations.
We decided to utilize the Winston logger library for logging events.

### Rationale

Error events provide the highest diagnostic value when investigating system failures or unexpected behavior. Logging all user actions would increase overhead, storage requirements, and complexity without providing enough value for the scope of this project. It is however generally a good idea to log account security related events such as attempts to sign in to or create new accounts especially when those attempts fail, since that could indicate a mayor problem in the system or malicious activity for a real system. Given time constraints and performance considerations, error and security focused logging is considered sufficient.

The choice to use winston.js as done because we are using Node.js and winston.js is one of if not the most commonly and easily used loggers for Node.js, as such it should be easy to implement and it should be easy to find information about how to solve any issues that may arise.

### Consequences

**Positive consequences:**
* Reduced performance overhead from logging
* Lower storage requirements
* Simpler logging configuration and maintenance

**Negative consequences:**
* Limited debugging information for insight on the system
* Less information available for debugging non-error-related issues
* Reduced support for detailed auditing and usage analysis

## ADR-004: Error handling - what errors should be reported to presentation

**Date**: 2026-02-18

**Status**: Accepted

### Context

What errors are most relevant to the user, what is not relevant and does not need to be viewed by the user

### Decision

We decided that users will only receive generalized, user-friendly error messages in the presentation layer.
Detailed backend error information will not be exposed to the frontend

### Rationale

Generalized error messages improve security by preventing leakage of internal system details, such as database structure, server configuration, or implementation logic. They also improve user experience by avoiding technical messages that are difficult to understand and do not help the user resolve the issue.

### Consequences

**Positive consequences:**
* Reduced security risk
* More user-friendly UI/UX
* Backend can be changed without affecting frontend

**Negative consequences:**
* Less details for user
* More backend work
* Debugging requires backend logs

## ADR-005: Declarative transactions

**Date**: 2026-01-20

**Status**: Accepted

### Context

You can either use programmatic or declarative transactions. 

### Decision

We decided to use declarative transactions that are called everytime a table from the database is fetched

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

## ADR-008: Persistant authentication

**Date**: 2026-01-20

**Status**: Accepted

### Context

The application requires a way to keep users authenticated across page reloads and browser sessions. Since the application uses client-side rendering, authentication state cannot rely solely on in-memory JavaScript variables. The solution must work with a browser-based frontend communicating with an Express backend via HTTP requests, and should integrate naturally with standard web security mechanisms

### Decision

We decided to implement persistent authentication using HTTP cookies sent in each request.

### Rationale

The alternative is to use other HTTP header such as Authorization with tokens but that is not any better than using cookies. 

### Consequences

**Positive consequences:**

*Cookies facilitates client side handling 
*Simple frontend implementation with no manual token
*Works naturally with Express and REST API

**Negative consequences:**

*Reinvent the HTTP sessions by writing session management is extra "unnecessary" work

## ADR-009: How to use Git with main or branches

**Date**: 2026-01-20

**Status**: Accepted

### Context

The team collaborates on the same codebase and needs a structured way to develop features, fix bugs, and integrate changes without destabilizing the main code line. Direct commits to a single branch increase the risk of conflicts, broken builds, and unclear project history however branches require more work with push request and code evaluations.

### Decision

The team decided to use branches

### Rationale

Using branches allow team members to work more independently without risking conflicting merges that can accidentally remove important code, it also improves code quality by forcing code evaluations.

### Consequences

**Positive consequences:**

* Parallel development is easier
* Main branch is more stable and secure
* Better commit history

**Negative consequences:**

* More overhead in terms of push request and code evaluation
* Requires team discipline

## ADR-010: Backend and frontend layers

**Date**: 2026-01-20

**Status**: Accepted

### Context
Which layers to have in the frontend and backend must be planned to get a proper system design

### Decision
We decided to implement a layered architecture with a clear separation between frontend and backend, and with the backend further divided into application, domain, and repository layers, as illustrated below:
<img width="470" height="284" alt="image" src="https://github.com/user-attachments/assets/93785320-07ab-4fa6-9894-fd3d211e8699" />

### Rationale
Each layer has a single, well-defined responsibility, making the system easier to understand and maintain.

### Consequences

**Positive consequences:**

* Supports scalability and long-term evolution of the system

**Negative consequences:**

* Requires architectural discipline from developers to avoid bypassing layers
* Increased initial complexity compared to a simpler, tightly coupled design

## ADR-011: Cloud Platform

**Date**: 2026-01-20

**Status**: Accepted

### Context
What cloud platform to deploy the application too.

### Decision
We decided to use the cloud platform Azure

### Rationale
Its free for KTH students, a guide is provided and is known to be user friendly.

### Consequences

**Positive consequences:**

* Clean developer experience

**Negative consequences:**

* Limited regional availability

## ADR-012: General framework and build tools for Backend and Frontend

**Date**: 2026-01-20

**Status**: Accepted

### Context

The project needs a stable and well-understood set of frameworks and build tools for both backend and frontend development

### Decision

For frontend we decided to use single page application (SPA) with React 
For backend we decided to use Node.js with Express to build a REST API
For build tool we decided to use NPM

### Rationale

React's reactive data model aligns well with client side rendering
Node.js allows the backend to be written in JavaScript, enabling shared language and mental models across frontend and backend
Express is a minimal and flexible web framework that is widely adopted, well-documented
PostgreSQL is a proven, open-source relational database known for reliability
REST APIs provide a simple, well-understood contract between frontend and backend
NPM is the standard package manager for the JavaScript ecosystem

### Consequences

**Positive consequences:**

* Faster development through shared JavaScript tooling and language across the stack
* Good for the team that is familiar with the JS structure

**Negative consequences:**

* Less standardized and more risk around edge cases compared to Java structure
* Worse at CPU-intensive multi-threaded workloads compared to Java structure

## ADR-013: Communication

**Date**: 2026-02-04

**Status**: Accepted

### Context

The group needs a standard way of communication

### Decision

The group has decided that they will use discord as the default communication channel for both text and voice communication

### Rationale

Easy to setup, everyone has good knowledge about discord

### Consequences

**Positive consequences:**

* easy setup and minimal travel time
* good gui for use

**Negative consequences:**

* Minimal physical meetings can impact the group work 
* Worse audio quality than mumble or teamspeak

## ADR-014: Git branching method

**Date**: 2026-02-04

**Status**: Accepted

### Context

The group members need a standard way of creating branches 

### Decision

The group has decided that they will use person specific branches with the persons name as branch name

### Rationale

Easy to setup and everyone knows who did what

### Consequences

**Positive consequences:**

* easy setup
* easy to know who did what

**Negative consequences:**

* if people arent confined to certain parts of the code it can get messy if branches have edits across different layers

## ADR-015: Responsibilities

**Date**: 2026-02-04

**Status**: Accepted

### Context

The group members need set responsibilities on how to and what to work on

### Decision

The group has decided that they will preliminarly assign Yunzhu to frontend and the rest on Backend. 

### Rationale

There seems to be more need to have more people on backend work, if frontend demand gets bigger than it will be divided into two groups and 2 people will work on frontend

### Consequences

**Positive consequences:**

* Frontend will be very uniform because only 1 person is working on it
* Backend implementations can be discussed to greater effect 

**Negative consequences:**

* The Imbalance might create problems and maybe 3 people on backend is too much while 1 person on frontend is too little

## ADR-015: Package versions

**Date**: 2026-02-04

**Status**: Accepted

### Context

The project will need certain packages and each version might act differently.

### Decision

The group will use these packages:
    "bcrypt": "^6.0.0",
    "cls-hooked": "^4.2.2",
    "cookie-parser": "^1.4.7",
    "cors": "^2.8.6",
    "dotenv": "^17.2.3",
    "express": "^4.21.2",
    "express-validator": "^7.3.1",
    "jsonwebtoken": "^9.0.3",
    "pg": "^8.18.0",
    "sequelize": "^6.37.7",
    "verror": "^1.10.1"

### Rationale

To avoid unnecessaryhardship not all packages need to be up to date if the update means that there might be security risks, annoying regex, removed features

### Consequences

**Positive consequences:**

* Packages will be more flexible and the development will be easier 
* more stable releases will improve the security of the web app

**Negative consequences:**

* Old versions might become deprecated and code dependant on features that is removed might become bugs later and will need to be updated

## ADR-016: Error handling

**Date**: 2026-02-09

**Status**: Accepted

### Context

You can decide on different types of error handling such as local, centralized and others.

### Decision

We decided to use centralized error handling.

### Rationale

The decision to have centralized error handling was made because it is efficient and offers consistency.

### Consequences

**Positive consequences:**

* Error handling is easier to maintain

**Negative consequences:**

* single point of failure for error handling
* Reduced awareness of developer for specific errors

## ADR-017: Validation strategy

**Date**: 2026-02-18

**Status**: Accepted

### Context

The ApplicationApi currently performs input validation for every route using express-validator inline. For example, /apply validates that expertise and availability are non-empty arrays, and /update_application validates numeric IDs and alphanumeric status

### Decision

Adopt a specific validation strategy:

Apply these schemas per route instead of writing inline validation.

### Rationale

Consistency: Ensures validation rules are applied across the API.

### Consequences

**Positive consequences:**

* No overhead

**Negative consequences:**

* Less clean route definitions

## ADR-018: Authorization Dependency

**Date**: 2026-02-18

**Status**: Accepted

### Context

Currently, ApplicationApi routes that require recruiter-level access call Authorization.checkRecruiter(this.contr, req, res) directly within each route handler. This creates tight coupling between the controller (this.contr) and the authorization logic, making routes harder to maintain and test

### Decision

Adopt middleware-based authorization with centralized dependency management

### Rationale

Maintainability: Easier to update authorization rules without modifying each route individually
Security: Reduces risk of routes bypassing authorization due to human error.

### Consequences

**Positive consequences:**

* Routes are cleaner and easier to read

**Negative consequences:**

* Slight increase in initial complexity due to creating middleware functions

## ADR-019: Comments

**Date**: 2026-02-19

**Status**: Accepted

### Context

There should be some way of communicating/explaining code that anyone who has access to the codebase can access and understand at any given time.

### Decision

Use JSdoc style comments for every function call in backend and frontend with exception for duplicates in edge cases, however duplicate code is generally not good anyway.

### Rationale

JSDoc style comments like javadoc style comments are purposely crafted comments that explain functions short and concise but in good enough detail for anyone to understand

### Consequences

**Positive consequences:**

* Security: Reduces risk of human error with properly written comments
* Clean and uniform comment structure

**Negative consequences:**

* Maintance has to be addressed when updating old code and there is overhead to writing jsdoc comments

## ADR-020: Localization

**Date**: 2026-02-20

**Status**: Accepted

### Context

The application should support users who speak different languages. Since the system may be used by both Swedish and international users, the user interface must support multiple languages. All user-visible text should therefore be possible to translate without modifying the application logic.

### Decision

The system uses **i18next** for localization. All text on the website is stored in translation files and can be displayed in either **English or Swedish** depending on the user's language selection.

### Rationale

i18next is a widely used localization library for JavaScript applications and integrates well with React. It allows developers to separate UI text from application logic and manage translations in structured translation files.

This makes it easier to maintain the system and allows additional languages to be added in the future without major code changes.

### Consequences

**Positive consequences:**

* Supports both Swedish and English users
* UI text is separated from application logic
* Additional languages can easily be added in the future

**Negative consequences:**

* Developers must remember to add new UI text to translation files
* Slightly increased development complexity


## ADR-021: Backend unit testing strategy

**Date**: 2026-02-20

**Status**: Accepted

### Context

The backend contains critical business logic, database access, and API endpoints. To ensure the correctness of the system and prevent regressions when making changes, automated tests are needed.

### Decision

The backend uses **Jest** as the testing framework together with **Supertest** for testing HTTP endpoints.

### Rationale

Jest is a widely used and works well with Node.js. Supertest allows API endpoints to be tested. Testing all backend layers ensures that both business logic and API functionality behave correctly.

### Consequences

**Positive consequences:**

* Increased reliability of backend functionality
* Early detection of bugs

**Negative consequences:**

* Maintaning tests takes work


## ADR-022: Frontend unit testing strategy

**Date**: 2026-02-20

**Status**: Accepted

### Context

The frontend contains user interface components, UI logic, and interactions with the backend API. Automated testing is needed to verify that these components behave as expected and to prevent regressions when modifying the frontend code.

### Decision

The frontend uses **Vitest** as the unit testing framework and cover all frontend layers.

### Rationale

Vitest works well with React and is supposed to be simple and easy to setup and use. Automated testing helps ensure the reliability of the user interface and reduces the risk of introducing bugs when modifying frontend code.

### Consequences

**Positive consequences:**

* Improved reliability of frontend code
* Faster detection of problems with the frontend

**Negative consequences:**

* It takes more work to maintan the tests.


## ADR-023: Cross-browser testing strategy

**Date**: 2026-02-20

**Status**: Accepted

### Context

The application must function correctly across multiple web browsers. Different browsers may interpret JavaScript, CSS, and web APIs differently, which can lead to inconsistencies in how the application behaves.

### Decision

Before merging code into the **main** branch, the application is tested on the required browsers:

* Firefox
* Chrome
* Edge

### Rationale

Testing across multiple browsers ensures that the application behaves consistently for different users. Performing these tests before merging changes helps prevent browser-specific bugs from entering the main codebase.

### Consequences

**Positive consequences:**

* Improved compatibility across major browsers
* Reduced risk of browser-specific bugs
* More reliable user experience

**Negative consequences:**

* Additional manual testing effort before merging code
* Slightly slower development workflow


## ADR-024: Acceptance testing

**Date**: 2026-02-20

**Status**: Accepted

### Context

Unit tests verify individual components and functions, but they do not guarantee that the entire system works correctly from the user's perspective. End-to-end testing is therefore required to verify that the system behaves correctly when a user interacts with the website.

### Decision

The system uses **Cypress** for acceptance testing. Acceptance tests cover all pages on the website, main user flows and important interactions between frontend and backend.

### Rationale

Cypress allows developers to simulate real user interactions within a browser. This ensures that both the frontend and backend work correctly together and that the system behaves as expected from the user's perspective.

### Consequences

**Positive consequences:**

* Verifies the complete system behavior
* Detects integration issues between frontend and backend
* Increases confidence when deploying changes

**Negative consequences:**

* Tests can take longer to run compared to unit tests
* UI changes may require updates to acceptance tests


## ADR-025: Project documentation

**Date**: 2026-02-20

**Status**: Accepted

### Context

Future developers may need to understand, run, and extend the system after the current development team has finished the project. Without documentation, it may be difficult to understand how to set up the project or how the system is structured.

### Decision

The project repository includes a **README file** in GitHub that describes:

* How to install and run the project
* Required dependencies
* Environment variable configuration
* How to run tests
* The general structure of the project

### Rationale

Providing documentation lowers the barrier for future developers to continue development. It ensures that the system remains understandable and maintainable after the course project ends.

### Consequences

**Positive consequences:**

* Easier onboarding for new developers
* Clear instructions for running and testing the project
* Improved maintainability

**Negative consequences:**

* Documentation must be updated when the project changes

## ADR-026: Password Hashing with bcrypt

**Date**: 2026-02-20

**Status**: Accepted

### Context

The application requires users to authenticate using a username and password. Storing passwords in plain text would pose asecurity risk. Therefore a good idea is to hash passwords.

### Decision

The system uses bcrypt to hash user passwords before storing them in the database. Passwords are never stored in plain text. During authentication, the password provided by the user is compared with the stored hash using bcrypt’s comparison function.

### Rationale

By hashing passwords before storage, the system ensures that even if the database were compromised, attackers would not have direct access to user passwords.

### Consequences

**Positive consequences:**

* Improved security for user credentials

**Negative consequences:**

* we cant check our passwords in the database, making debugging harder