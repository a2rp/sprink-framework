# Spring Framework Notes: A Detailed Beginner's Course

![sprink framework notes overview](screenshot.png)

This repository is a step-by-step course for learning the **Spring Framework itself**. It starts with Java and web foundations, then builds understanding of the container, dependency injection, configuration, AOP, data access, transactions, Spring MVC, reactive web, testing, and production concerns. The goal is to help you explain what the framework is doing and make small applications you can test and maintain.

> **Spring Framework and Spring Boot are related, but they are not the same course.** Spring Framework provides core libraries and programming models. Spring Boot builds on Spring and adds conventions and convenient application setup. These notes focus on Framework concepts, including cases where configuration is explicit. See the separate Spring Boot notes for a Boot-first learning path.

## Who this course is for

This course is for beginners who can read basic Java or are willing to learn the required Java ideas as they appear. You should be able to create folders, edit text files, and run commands in a terminal. Prior Spring knowledge is not required. Basic HTML and HTTP familiarity helps with the web lessons, while SQL familiarity helps with persistence lessons; both are introduced before they are used deeply.

## How to study these notes

1. Follow lessons in order. Later lessons use words and ideas introduced earlier.
2. Type every code example into a small project. Read it aloud and identify each class's responsibility.
3. Run the example, then change one value or rule and predict the effect before running it again.
4. Attempt each exercise before opening its answer. Answers are included so the material is self-contained, but they are most useful after a real attempt.
5. Complete the capstone without copying it line by line. Use earlier lessons as references.
6. Keep a troubleshooting journal with the exact symptom, the evidence, the cause, and the fix.
7. Use the official reference guide for the exact Spring version in your project. APIs, defaults, and supported Java versions can change.

## Prerequisites and project setup

Install a JDK supported by the Spring Framework version you choose, a Java editor, and a build tool such as Maven or Gradle. Pick a compatible Framework version and use the matching official reference guide. Do not mix dependency versions from unrelated tutorials. Maven examples will use project-local wrapper commands when a wrapper is available.

Some lessons show a minimal dependency or configuration fragment rather than a complete build file. Treat versions as project choices: consult the framework's compatibility guidance and let one dependency-management strategy control the related Spring artifacts. A small plain Java configuration project is useful for learning the core container; a web project can add Spring MVC later. Spring Boot is optional for the framework concepts in the first lessons, but its conventions may hide setup that this course intends to teach explicitly.

## Course map

| Lesson | Subject | Status |
|---|---|---|
| 00 | [Java and web foundations](lessons/00-java-and-web-foundations.md) | Complete |
| 01 | [Spring Framework overview and architecture](lessons/01-spring-framework-overview-and-architecture.md) | Complete |
| 02 | [IoC container and application context](lessons/02-ioc-container-and-application-context.md) | Complete |
| 03 | [Beans, configuration, and lifecycle](lessons/03-beans-configuration-and-lifecycle.md) | Complete |
| 04 | [Dependency injection and autowiring](lessons/04-dependency-injection-and-autowiring.md) | Complete |
| 05 | [Component scanning and bean scopes](lessons/05-component-scanning-and-bean-scopes.md) | Complete |
| 06 | [Environment, properties, and profiles](lessons/06-environment-properties-and-profiles.md) | Complete |
| 07 | [Resources, events, and internationalization](lessons/07-resources-events-and-internationalization.md) | Complete |
| 08 | [SpEL and type conversion](lessons/08-spel-and-type-conversion.md) | Complete |
| 09 | [AOP, proxies, advice, and pointcuts](lessons/09-aop-proxies-advice-and-pointcuts.md) | Complete |
| 10 | [Validation, data binding, and formatting](lessons/10-validation-data-binding-and-formatting.md) | Complete |
| 11 | [Spring JDBC and data access](lessons/11-spring-jdbc-and-data-access.md) | Complete |
| 12 | [ORM, JPA, and Hibernate integration](lessons/12-orm-jpa-and-hibernate-integration.md) | Complete |
| 13 | [Transaction management and consistency](lessons/13-transaction-management-and-consistency.md) | Complete |
| 14 | [Spring MVC architecture and setup](lessons/14-spring-mvc-architecture-and-setup.md) | Complete |
| 15 | [MVC controllers, routes, and request data](lessons/15-mvc-controllers-routes-and-request-data.md) | Complete |
| 16 | [HTTP message conversion and JSON](lessons/16-http-message-conversion-and-json.md) | Complete |
| 17 | [Form handling, validation, and view models](lessons/17-form-handling-validation-and-view-models.md) | Complete |
| 18 | [Exception handling, interceptors, and filters](lessons/18-exception-handling-interceptors-and-filters.md) | Complete |
| 19 | [REST API design with Spring MVC](lessons/19-rest-api-design-with-spring-mvc.md) | Complete |
| 20 | [Async processing, scheduling, and events](lessons/20-async-processing-scheduling-and-events.md) | Complete |
| 21 | [WebSocket and STOMP messaging](lessons/21-websocket-and-stomp-messaging.md) | Complete |
| 22 | [Spring WebFlux and reactive foundations](lessons/22-spring-webflux-and-reactive-foundations.md) | Complete |
| 23 | [HTTP clients and service integration](lessons/23-http-clients-and-service-integration.md) | Complete |
| 24 | [Testing Spring Core and MVC applications](lessons/24-testing-spring-core-and-mvc-applications.md) | Complete |
| 25 | [Security integration and application boundaries](lessons/25-security-integration-and-application-boundaries.md) | Complete |
| 26 | [Performance, caching, and resource management](lessons/26-performance-caching-and-resource-management.md) | Complete |
| 27 | [Configuration, logging, and production readiness](lessons/27-configuration-logging-and-production-readiness.md) | Complete |
| 28 | [Capstone and practice challenges](lessons/28-capstone-and-practice-challenges.md) | Complete |
| 29 | [Glossary, troubleshooting, and learning path](lessons/29-glossary-troubleshooting-and-learning-path.md) | Complete |

“Complete” means the lesson has explanations, runnable or clearly scoped examples, exercises with answers, and a challenge with a worked solution. During authoring, “Planned” indicated an empty placeholder waiting for its turn in the sequence.

**Course status: all 30 lessons are complete.** Each lesson contains beginner-oriented explanations, examples, practice with answers, and a worked challenge. Review README and lesson contents against your selected Spring/Java versions before applying examples to a real deployment.

## What you will be able to do

By the end, you should be able to describe how Spring creates and wires objects; choose configuration styles and bean scopes intentionally; use AOP and validation for appropriate cross-cutting work; access relational data with JDBC or ORM integration; reason about transaction boundaries; follow a request through Spring MVC; compare servlet and reactive web programming; write useful unit and integration tests; and diagnose common configuration and runtime problems.

## Course project

The capstone gradually builds a small library catalog application. It will include a framework-managed service layer, a web interface and API, validation, persistence, transaction boundaries, tests, and operational configuration. Each lesson adds one concept so that the final project combines rather than introduces all of them at once.

## Learning and safety notes

Examples are educational starting points, not universal production configurations. Keep passwords and API keys out of source control. Validate untrusted input at application boundaries, use transactions around related data changes, avoid exposing internal exception details, and review security configuration before deployment. Prefer constructor injection for required dependencies. Add tests for behavior that matters, not merely for framework annotations.

## Official documentation

- [Spring Framework Reference](https://docs.spring.io/spring-framework/reference/)
- [Core technologies and IoC container](https://docs.spring.io/spring-framework/reference/core/beans.html)
- [Spring Web MVC](https://docs.spring.io/spring-framework/reference/web/webmvc.html)
- [Spring Framework testing](https://docs.spring.io/spring-framework/reference/testing.html)
- [Spring Framework project page](https://spring.io/projects/spring-framework)

## License

These notes are available under the MIT License. See [LICENSE](LICENSE).
