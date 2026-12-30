# HTTP and REST API Notes

A beginner-friendly, hands-on guide to how web clients and APIs communicate. Learn to read HTTP requests and responses, design clear REST endpoints, protect data, troubleshoot failures, and build a small API from the ground up.

The course contains **64 chapters** in a progressive learning path. Each chapter explains its topic in plain language, uses practical examples, and includes questions or exercises with solutions and a solved coding challenge.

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

Begin with [Chapter 001 - Follow the HTTP and REST API Learning Path](notes/001-follow-the-http-and-rest-api-learning-path.md), then move forward in order. Chapters build on earlier ideas, so practice each example before moving ahead.

For each chapter:

1. Read the main explanation and trace the examples.
2. Try the exercises before looking at the solutions.
3. Recreate the coding challenge in pseudocode or your preferred language.
4. Change an example and predict the result before running it.
5. Keep practice requests and credentials in a local test environment.

## Learning path

### Foundations and HTTP messages - Chapters 001-014

Start with the learning path, client-server model, URLs, DNS, transport basics, HTTP message structure, headers, bodies, content types, JSON, paths, and query parameters.

- [Chapter 001 - Follow the HTTP and REST API Learning Path](notes/001-follow-the-http-and-rest-api-learning-path.md)
- [Chapter 002 - Understand What an API Does](notes/002-understand-what-an-api-does.md)
- [Chapter 003 - Learn the Client-Server Model](notes/003-learn-the-client-server-model.md)
- [Chapter 004 - Trace an HTTP Request and Response](notes/004-trace-an-http-request-and-response.md)
- [Chapter 005 - Read and Build a URL](notes/005-read-and-build-a-url.md)
- [Chapter 006 - Understand DNS, Hostnames, and Addresses](notes/006-understand-dns-hostnames-and-addresses.md)
- [Chapter 007 - Understand Ports, TCP, and TLS](notes/007-understand-ports-tcp-and-tls.md)
- [Chapter 008 - Read the Shape of an HTTP Message](notes/008-read-the-shape-of-an-http-message.md)
- [Chapter 009 - Build an HTTP Request](notes/009-build-an-http-request.md)
- [Chapter 010 - Understand an HTTP Response](notes/010-understand-an-http-response.md)
- [Chapter 011 - Use HTTP Headers with Purpose](notes/011-use-http-headers-with-purpose.md)
- [Chapter 012 - Send Bodies and Choose Content Types](notes/012-send-bodies-and-choose-content-types.md)
- [Chapter 013 - Read and Write JSON](notes/013-read-and-write-json.md)
- [Chapter 014 - Use Paths and Query Parameters](notes/014-use-paths-and-query-parameters.md)

### Methods and status codes - Chapters 015-022

Learn how methods describe intended operations, how safe and idempotent behavior differs, and how to select clear status codes.

- [Chapter 015 - Choose the Right HTTP Method](notes/015-choose-the-right-http-method.md)
- [Chapter 016 - Use GET and HEAD for Reading](notes/016-use-get-and-head-for-reading.md)
- [Chapter 017 - Create Resources with POST](notes/017-create-resources-with-post.md)
- [Chapter 018 - Update Resources with PUT and PATCH](notes/018-update-resources-with-put-and-patch.md)
- [Chapter 019 - Remove and Inspect Resources](notes/019-remove-and-inspect-resources.md)
- [Chapter 020 - Understand Safe, Idempotent, and Cacheable Methods](notes/020-understand-safe-idempotent-and-cacheable-methods.md)
- [Chapter 021 - Group HTTP Status Codes](notes/021-group-http-status-codes.md)
- [Chapter 022 - Choose Useful Status Codes](notes/022-choose-useful-status-codes.md)

### REST design and data behavior - Chapters 023-032

Model resources, relationships, endpoint paths, CRUD behavior, API versions, pagination, filtering, validation, and error responses.

- [Chapter 023 - Understand REST Constraints](notes/023-understand-rest-constraints.md)
- [Chapter 024 - Model API Resources](notes/024-model-api-resources.md)
- [Chapter 025 - Design Clear Endpoints](notes/025-design-clear-endpoints.md)
- [Chapter 026 - Map CRUD Operations to HTTP](notes/026-map-crud-operations-to-http.md)
- [Chapter 027 - Model Resource Relationships](notes/027-model-resource-relationships.md)
- [Chapter 028 - Version an API Carefully](notes/028-version-an-api-carefully.md)
- [Chapter 029 - Paginate Large Collections](notes/029-paginate-large-collections.md)
- [Chapter 030 - Filter, Sort, and Search Results](notes/030-filter-sort-and-search-results.md)
- [Chapter 031 - Validate API Inputs](notes/031-validate-api-inputs.md)
- [Chapter 032 - Design Consistent API Errors](notes/032-design-consistent-api-errors.md)

### Identity, security, and access - Chapters 033-042

Separate identity from permissions, learn common credential patterns, understand browser cross-origin behavior, protect traffic, and control abuse.

- [Chapter 033 - Separate Authentication and Authorization](notes/033-separate-authentication-and-authorization.md)
- [Chapter 034 - Protect APIs with API Keys](notes/034-protect-apis-with-api-keys.md)
- [Chapter 035 - Understand Basic Authentication Safely](notes/035-understand-basic-authentication-safely.md)
- [Chapter 036 - Use Bearer Tokens and JWT](notes/036-use-bearer-tokens-and-jwt.md)
- [Chapter 037 - Understand OAuth and OpenID Connect](notes/037-understand-oauth-and-openid-connect.md)
- [Chapter 038 - Use Cookies and Sessions](notes/038-use-cookies-and-sessions.md)
- [Chapter 039 - Understand Cross-Origin Requests](notes/039-understand-cross-origin-requests.md)
- [Chapter 040 - Protect Data in Transit with TLS](notes/040-protect-data-in-transit-with-tls.md)
- [Chapter 041 - Recognize Common API Security Risks](notes/041-recognize-common-api-security-risks.md)
- [Chapter 042 - Control Traffic with Rate Limits](notes/042-control-traffic-with-rate-limits.md)

### Performance, resilience, and integrations - Chapters 043-051

Cover cache behavior, validators, compression, timeouts, safe retries, HTTP versions, intermediaries, webhooks, and file transfer.

- [Chapter 043 - Use HTTP Caching](notes/043-use-http-caching.md)
- [Chapter 044 - Revalidate Responses with ETags](notes/044-revalidate-responses-with-etags.md)
- [Chapter 045 - Compress HTTP Responses](notes/045-compress-http-responses.md)
- [Chapter 046 - Handle Timeouts and Retries](notes/046-handle-timeouts-and-retries.md)
- [Chapter 047 - Make Repeated Requests Safe with Idempotency Keys](notes/047-make-repeated-requests-safe-with-idempotency-keys.md)
- [Chapter 048 - Compare HTTP/1.1, HTTP/2, and HTTP/3](notes/048-compare-http-versions.md)
- [Chapter 049 - Understand Proxies, Gateways, Load Balancers, and CDNs](notes/049-understand-proxies-gateways-and-cdns.md)
- [Chapter 050 - Design and Secure Webhooks](notes/050-design-and-secure-webhooks.md)
- [Chapter 051 - Upload and Download Files Safely](notes/051-upload-and-download-files.md)

### Contracts, testing, operations, and tools - Chapters 052-058

Describe API behavior, test it, inspect traffic, monitor production, deploy safely, and review conventions before release.

- [Chapter 052 - Describe an API with OpenAPI](notes/052-describe-apis-with-openapi.md)
- [Chapter 053 - Test API Behavior](notes/053-test-api-behavior.md)
- [Chapter 054 - Send API Requests from the Command Line](notes/054-send-api-requests-from-the-command-line.md)
- [Chapter 055 - Inspect Requests in Browser Developer Tools](notes/055-inspect-requests-in-browser-tools.md)
- [Chapter 056 - Log, Monitor, and Trace API Traffic](notes/056-log-monitor-and-trace-api-traffic.md)
- [Chapter 057 - Configure and Deploy an API Safely](notes/057-configure-and-deploy-an-api-safely.md)
- [Chapter 058 - Review Practical API Design Conventions](notes/058-review-api-design-conventions.md)

### Project and final review - Chapters 059-064

Apply the ideas in a small project, practice with solved problems, check understanding, debug systematically, and follow a beginner study plan.

- [Chapter 059 - Build a Small REST API Project](notes/059-build-a-small-rest-api-project.md)
- [Chapter 060 - Practice with Solved HTTP and API Exercises](notes/060-practice-with-solved-api-exercises.md)
- [Chapter 061 - Check Understanding with a Solved Quiz](notes/061-check-understanding-with-a-solved-quiz.md)
- [Chapter 062 - Use a Practical API Debugging Checklist](notes/062-use-a-practical-api-debugging-checklist.md)
- [Chapter 063 - Review Essential HTTP and API Terms](notes/063-review-essential-http-and-api-terms.md)
- [Chapter 064 - Follow a Beginner HTTP and API Study Plan](notes/064-follow-a-beginner-api-study-plan.md)

## Practice safely

Use a local or approved test environment for requests that create, update, or delete data. Keep credentials out of source files, command history, screenshots, logs, and shared network traces. Use fabricated records when practicing and check the target environment before sending a state-changing request.

## License

This repository is distributed under the MIT License. See [LICENSE](LICENSE) for the terms.
