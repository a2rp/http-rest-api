# HTTP and REST API Notes

![http rest api notes overview](screenshot.png)

A beginner-friendly, hands-on guide to how web clients and APIs communicate. Learn to read HTTP requests and responses, design clear REST endpoints, protect data, troubleshoot failures, and build a small API from the ground up.

The course contains **64 lessons** in a progressive learning path. Each lesson explains its topic in plain language, uses practical examples, and includes questions or exercises with solutions and a solved coding challenge.

## Who this is for

These notes are for learners who want to understand APIs before relying on a particular programming language or framework. Familiarity with basic computer use is enough to begin. You can apply the concepts later in the server or client language of your choice.

## What you will learn

- How HTTP requests, responses, methods, headers, status codes, URLs, and JSON work.
- How to model resources and design consistent REST endpoints.
- How to validate input, return useful errors, and support filtering and pagination.
- How authentication, authorization, browser cross-origin rules, and transport security differ.
- How caching, retries, idempotency, proxies, and webhooks affect reliability.
- How to transfer files, describe an API contract, test behavior, and inspect requests.
- How to monitor, debug, deploy, and review an API safely.
- How to put the concepts together in a small REST API project.

## Start here

Begin with [Lesson 001 - Follow the HTTP and REST API Learning Path](lessons/001-follow-the-http-and-rest-api-learning-path.md), then move forward in order. Lessons build on earlier ideas, so practice each example before moving ahead.

For each lesson:

1. Read the main explanation and trace the examples.
2. Try the exercises before looking at the solutions.
3. Recreate the coding challenge in pseudocode or your preferred language.
4. Change an example and predict the result before running it.
5. Keep practice requests and credentials in a local test environment.

## Learning path

### Foundations and HTTP messages - Lessons 001-014

Start with the learning path, client-server model, URLs, DNS, transport basics, HTTP message structure, headers, bodies, content types, JSON, paths, and query parameters.

- [Lesson 001 - Follow the HTTP and REST API Learning Path](lessons/001-follow-the-http-and-rest-api-learning-path.md)
- [Lesson 002 - Understand What an API Does](lessons/002-understand-what-an-api-does.md)
- [Lesson 003 - Learn the Client-Server Model](lessons/003-learn-the-client-server-model.md)
- [Lesson 004 - Trace an HTTP Request and Response](lessons/004-trace-an-http-request-and-response.md)
- [Lesson 005 - Read and Build a URL](lessons/005-read-and-build-a-url.md)
- [Lesson 006 - Understand DNS, Hostnames, and Addresses](lessons/006-understand-dns-hostnames-and-addresses.md)
- [Lesson 007 - Understand Ports, TCP, and TLS](lessons/007-understand-ports-tcp-and-tls.md)
- [Lesson 008 - Read the Shape of an HTTP Message](lessons/008-read-the-shape-of-an-http-message.md)
- [Lesson 009 - Build an HTTP Request](lessons/009-build-an-http-request.md)
- [Lesson 010 - Understand an HTTP Response](lessons/010-understand-an-http-response.md)
- [Lesson 011 - Use HTTP Headers with Purpose](lessons/011-use-http-headers-with-purpose.md)
- [Lesson 012 - Send Bodies and Choose Content Types](lessons/012-send-bodies-and-choose-content-types.md)
- [Lesson 013 - Read and Write JSON](lessons/013-read-and-write-json.md)
- [Lesson 014 - Use Paths and Query Parameters](lessons/014-use-paths-and-query-parameters.md)

### Methods and status codes - Lessons 015-022

Learn how methods describe intended operations, how safe and idempotent behavior differs, and how to select clear status codes.

- [Lesson 015 - Choose the Right HTTP Method](lessons/015-choose-the-right-http-method.md)
- [Lesson 016 - Use GET and HEAD for Reading](lessons/016-use-get-and-head-for-reading.md)
- [Lesson 017 - Create Resources with POST](lessons/017-create-resources-with-post.md)
- [Lesson 018 - Update Resources with PUT and PATCH](lessons/018-update-resources-with-put-and-patch.md)
- [Lesson 019 - Remove and Inspect Resources](lessons/019-remove-and-inspect-resources.md)
- [Lesson 020 - Understand Safe, Idempotent, and Cacheable Methods](lessons/020-understand-safe-idempotent-and-cacheable-methods.md)
- [Lesson 021 - Group HTTP Status Codes](lessons/021-group-http-status-codes.md)
- [Lesson 022 - Choose Useful Status Codes](lessons/022-choose-useful-status-codes.md)

### REST design and data behavior - Lessons 023-032

Model resources, relationships, endpoint paths, CRUD behavior, API versions, pagination, filtering, validation, and error responses.

- [Lesson 023 - Understand REST Constraints](lessons/023-understand-rest-constraints.md)
- [Lesson 024 - Model API Resources](lessons/024-model-api-resources.md)
- [Lesson 025 - Design Clear Endpoints](lessons/025-design-clear-endpoints.md)
- [Lesson 026 - Map CRUD Operations to HTTP](lessons/026-map-crud-operations-to-http.md)
- [Lesson 027 - Model Resource Relationships](lessons/027-model-resource-relationships.md)
- [Lesson 028 - Version an API Carefully](lessons/028-version-an-api-carefully.md)
- [Lesson 029 - Paginate Large Collections](lessons/029-paginate-large-collections.md)
- [Lesson 030 - Filter, Sort, and Search Results](lessons/030-filter-sort-and-search-results.md)
- [Lesson 031 - Validate API Inputs](lessons/031-validate-api-inputs.md)
- [Lesson 032 - Design Consistent API Errors](lessons/032-design-consistent-api-errors.md)

### Identity, security, and access - Lessons 033-042

Separate identity from permissions, learn common credential patterns, understand browser cross-origin behavior, protect traffic, and control abuse.

- [Lesson 033 - Separate Authentication and Authorization](lessons/033-separate-authentication-and-authorization.md)
- [Lesson 034 - Protect APIs with API Keys](lessons/034-protect-apis-with-api-keys.md)
- [Lesson 035 - Understand Basic Authentication Safely](lessons/035-understand-basic-authentication-safely.md)
- [Lesson 036 - Use Bearer Tokens and JWT](lessons/036-use-bearer-tokens-and-jwt.md)
- [Lesson 037 - Understand OAuth and OpenID Connect](lessons/037-understand-oauth-and-openid-connect.md)
- [Lesson 038 - Use Cookies and Sessions](lessons/038-use-cookies-and-sessions.md)
- [Lesson 039 - Understand Cross-Origin Requests](lessons/039-understand-cross-origin-requests.md)
- [Lesson 040 - Protect Data in Transit with TLS](lessons/040-protect-data-in-transit-with-tls.md)
- [Lesson 041 - Recognize Common API Security Risks](lessons/041-recognize-common-api-security-risks.md)
- [Lesson 042 - Control Traffic with Rate Limits](lessons/042-control-traffic-with-rate-limits.md)

### Performance, resilience, and integrations - Lessons 043-051

Cover cache behavior, validators, compression, timeouts, safe retries, HTTP versions, intermediaries, webhooks, and file transfer.

- [Lesson 043 - Use HTTP Caching](lessons/043-use-http-caching.md)
- [Lesson 044 - Revalidate Responses with ETags](lessons/044-revalidate-responses-with-etags.md)
- [Lesson 045 - Compress HTTP Responses](lessons/045-compress-http-responses.md)
- [Lesson 046 - Handle Timeouts and Retries](lessons/046-handle-timeouts-and-retries.md)
- [Lesson 047 - Make Repeated Requests Safe with Idempotency Keys](lessons/047-make-repeated-requests-safe-with-idempotency-keys.md)
- [Lesson 048 - Compare HTTP/1.1, HTTP/2, and HTTP/3](lessons/048-compare-http-versions.md)
- [Lesson 049 - Understand Proxies, Gateways, Load Balancers, and CDNs](lessons/049-understand-proxies-gateways-and-cdns.md)
- [Lesson 050 - Design and Secure Webhooks](lessons/050-design-and-secure-webhooks.md)
- [Lesson 051 - Upload and Download Files Safely](lessons/051-upload-and-download-files.md)

### Contracts, testing, operations, and tools - Lessons 052-058

Describe API behavior, test it, inspect traffic, monitor production, deploy safely, and review conventions before release.

- [Lesson 052 - Describe an API with OpenAPI](lessons/052-describe-apis-with-openapi.md)
- [Lesson 053 - Test API Behavior](lessons/053-test-api-behavior.md)
- [Lesson 054 - Send API Requests from the Command Line](lessons/054-send-api-requests-from-the-command-line.md)
- [Lesson 055 - Inspect Requests in Browser Developer Tools](lessons/055-inspect-requests-in-browser-tools.md)
- [Lesson 056 - Log, Monitor, and Trace API Traffic](lessons/056-log-monitor-and-trace-api-traffic.md)
- [Lesson 057 - Configure and Deploy an API Safely](lessons/057-configure-and-deploy-an-api-safely.md)
- [Lesson 058 - Review Practical API Design Conventions](lessons/058-review-api-design-conventions.md)

### Project and final review - Lessons 059-064

Apply the ideas in a small project, practice with solved problems, check understanding, debug systematically, and follow a beginner study plan.

- [Lesson 059 - Build a Small REST API Project](lessons/059-build-a-small-rest-api-project.md)
- [Lesson 060 - Practice with Solved HTTP and API Exercises](lessons/060-practice-with-solved-api-exercises.md)
- [Lesson 061 - Check Understanding with a Solved Quiz](lessons/061-check-understanding-with-a-solved-quiz.md)
- [Lesson 062 - Use a Practical API Debugging Checklist](lessons/062-use-a-practical-api-debugging-checklist.md)
- [Lesson 063 - Review Essential HTTP and API Terms](lessons/063-review-essential-http-and-api-terms.md)
- [Lesson 064 - Follow a Beginner HTTP and API Study Plan](lessons/064-follow-a-beginner-api-study-plan.md)

## Practice safely

Use a local or approved test environment for requests that create, update, or delete data. Keep credentials out of source files, command history, screenshots, logs, and shared network traces. Use fabricated records when practicing and check the target environment before sending a state-changing request.

## License

This repository is distributed under the MIT License. See [LICENSE](LICENSE) for the terms.
