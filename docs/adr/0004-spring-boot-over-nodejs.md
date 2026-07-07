# ADR-0004: Why Spring Boot over Node.js

## Status
Accepted

## Context
When deciding on the backend framework two main options were considered: 
Spring Boot and Node.js/Express. Spring Boot is a long-standing, well-tested 
framework with a large ecosystem and community, with features such as 
dependency injection and security built in. It features strong typing via Java, 
meaning bugs are caught at compile time rather than at runtime. It is the 
industry standard in many sectors such as finance and enterprise, and has 
excellent testing support through JUnit and Testcontainers. Java is also my 
primary language, meaning I can focus on engineering depth rather than learning 
a new language simultaneously.

Node.js/Express would have offered the opportunity to use JavaScript across 
both the frontend and backend. It is lightweight and quick to set up a simple 
API, and npm provides a large ecosystem of packages. However JavaScript is not 
strongly typed, which allows for more runtime errors to occur. While this could 
be remedied by using TypeScript, it does not address the fact that Node.js is 
very unopinionated — all architectural decisions would need to be made manually. 
Furthermore, Spring Boot's integrations with PostgreSQL, Redis, and WebSockets 
are mature and well documented, allowing more time to be spent building features 
rather than wiring dependencies together.

## Decision
Use Spring Boot due to its large mature ecosystem, familiarity with the Java 
language, and intuitive integration with PostgreSQL, Redis, and WebSockets.

## Consequences
The positive consequences are Spring Boot's large and mature ecosystem, 
intuitive integrations with Redis, WebSockets, and PostgreSQL, and its 
relevance as an employable framework used across finance and enterprise. 
Additionally, being well versed in Java means Spring Boot will be more 
intuitive to work with throughout the project. The negative consequence is 
that setting up a basic API in Spring Boot is more time consuming than a 
lightweight alternative like Express — mitigated by using Spring Initializr 
to scaffold the project with dependencies wired up.