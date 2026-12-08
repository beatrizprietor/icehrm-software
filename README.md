# IceHRM Recruitment API – Documentation Enhancement Project

## Project overview

This project enhances the existing IceHRM Recruitment API documentation as part of an individual Technical Writing and API Documentation assignment for the TCLoc Master's programme at the University of Strasbourg.

IceHRM is a human resources management software solution that provides a REST API covering various HR processes, including recruitment.

The project focuses on improving the accessibility, usability, information architecture, and Developer Experience (DX) of the Recruitment API documentation.

## Quick access

| Resource | Link |
| --- | --- |
| Technical documentation | [GitHub Wiki](https://github.com/beatrizprietor/icehrm-software/wiki) |
| Interactive API documentation | [Swagger UI](https://petstore.swagger.io/?url=https%3A%2F%2Fraw.githubusercontent.com%2Fbeatrizprietor%2Ficehrm-software%2Fmain%2Fswagger%2Fopenapi.yaml) |
| OpenAPI specification | [openapi.yaml](swagger/openapi.yaml) |
| Documentation audit | [Documentation Audit](audit/documentation-audit.md) |
| Visual resources | [Diagrams](assets/diagrams/) and [Screenshots](screenshots/) |

## Background and rationale

As a freelance SEO content writer with clients in the HR and recruitment software industry, I am familiar with recruitment workflows and HR technology.

A preliminary audit of the existing IceHRM API documentation identified several opportunities for improvement:

- Limited guidance for developers getting started with the API.
- Fragmented connection and authentication instructions.
- Lack of task-oriented documentation.
- Limited request and response examples.
- Insufficient troubleshooting guidance.
- Opportunities to improve information architecture and visual documentation.

These findings informed the documentation strategy, topic selection, and content development.

## Project objectives

The main objective of this project is to improve the Developer Experience (DX) by helping users understand, configure, and work with the Recruitment API more independently.

To address the gaps identified during the documentation audit, the project provides:

- A clear and logical information architecture.
- Structured API onboarding and authentication guidance.
- Practical, step-by-step instructions for recruitment operations.
- Detailed API reference and troubleshooting documentation.
- Screenshots and diagrams to support technical explanations.
- An interactive OpenAPI specification documenting two recruitment endpoints.

## Target audience

The documentation is primarily intended for:

- Junior developers.
- HR technology integration specialists.
- Technical HR administrators.

Users are expected to have a basic understanding of REST APIs, HTTP methods, and JSON, but no previous experience with the IceHRM API.

## Information architecture

The GitHub Wiki contains 10 documentation topics organised into four main sections.

Each topic follows a concept, task, or reference documentation template.

### Overview

| Topic | Type |
| --- | --- |
| Understanding the IceHRM Recruitment API | Concept |

### Getting started

| Topic | Type |
| --- | --- |
| Configure Your IceHRM API Connection | Task |
| Authenticate API Requests Using a Personal Access Token | Task |
| Prepare Your First API Request | Task |

### Recruitment operations

| Topic | Type |
| --- | --- |
| Retrieve Active Job Postings | Task |
| Retrieve Job Posting Details | Task |
| Retrieve Candidate Information | Task |
| Retrieve Candidate Interviews and Notes | Task |

### Reference

| Topic | Type |
| --- | --- |
| Recruitment API Endpoint Reference | Reference |
| API Error Codes and Troubleshooting Reference | Reference |

The Wiki also includes a dedicated Home page and a customised navigation sidebar to help users locate relevant information.

## Project scope

The documentation covers five read-only recruitment endpoints:

| HTTP method | Endpoint | Purpose |
| --- | --- | --- |
| GET | `/jobs` | Retrieve active job postings |
| GET | `/job/{id}` | Retrieve individual job posting details |
| GET | `/candidate/{id}` | Retrieve candidate information |
| GET | `/candidate/{id}/interviews` | Retrieve candidate interviews |
| GET | `/candidate/{id}/notes` | Retrieve candidate notes |

The project does not cover the entire IceHRM API or involve the development of new API functionality.

## Interactive API documentation

An OpenAPI 3.0.3 specification was created using Swagger Editor and is available through Swagger UI.

The specification documents two recruitment endpoints:

- `GET /jobs`
- `GET /job/{id}`

It includes:

- Operation descriptions.
- Bearer token authentication.
- Path parameter documentation.
- HTTP response codes.
- JSON response examples.
- Reusable data schemas.
- Reusable error response definitions.

The YAML specification is stored and versioned in this GitHub repository, following a docs-as-code approach.

[Explore the API in Swagger UI](https://petstore.swagger.io/?url=https%3A%2F%2Fraw.githubusercontent.com%2Fbeatrizprietor%2Ficehrm-software%2Fmain%2Fswagger%2Fopenapi.yaml)

[View the OpenAPI specification](swagger/openapi.yaml)

## Visual documentation

The documentation incorporates custom SVG diagrams and screenshots from the official IceHRM documentation.

The diagrams illustrate technical concepts and procedures, including:

- API request and response communication.
- API URL structure.
- Personal Access Token authentication.
- HTTP request and response anatomy.
- Recruitment data retrieval.
- Path parameters.
- Secure handling of candidate data.
- API troubleshooting.

Screenshots provide additional context by connecting API resources to the corresponding features in the IceHRM user interface.

## Deliverables

| Deliverable | Description | Status |
| --- | --- | --- |
| Documentation audit | Identification of gaps in the existing documentation | Completed |
| Information architecture | Logical organisation of documentation topics | Completed |
| GitHub Wiki | 10 documentation topics | Completed |
| Concept documentation | 1 concept topic | Completed |
| Task documentation | 7 task topics | Completed |
| Reference documentation | 2 reference topics | Completed |
| Visual documentation | Screenshots and custom SVG diagrams | Completed |
| Documentation navigation | Home page, sidebar, and cross-references | Completed |
| OpenAPI specification | Documentation of two recruitment endpoints | Completed |
| Swagger UI | Interactive visualisation of the OpenAPI specification | Completed |

## Repository structure

    icehrm-software/
    ├── assets/
    │   └── diagrams/
    ├── audit/
    │   └── documentation-audit.md
    ├── screenshots/
    ├── swagger/
    │   └── openapi.yaml
    └── README.md

The technical documentation topics are maintained separately in the GitHub Wiki.

## Tools and technologies

| Tool or technology | Purpose |
| --- | --- |
| GitHub | Version control and project management |
| GitHub Wiki | Technical documentation publishing |
| Markdown | Documentation authoring |
| SVG | Technical diagrams |
| OpenAPI 3.0.3 | API specification |
| YAML | Structured API specification format |
| Swagger Editor | OpenAPI authoring and validation |
| Swagger UI | Interactive API documentation |

## Original documentation

This project is based on the existing official IceHRM documentation:

- [IceHRM API Documentation](https://icehrm.com/docs/api-docs/)
- [IceHRM Recruitment API](https://icehrm.com/docs/api-docs/recruitment/)
- [IceHRM Authentication API](https://icehrm.com/docs/api-docs/authentication/)
- [IceHRM Recruitment Module](https://icehrm.com/docs/recruitment/)

## Project status

All required project deliverables have been completed.

The technical documentation and interactive API specification are available through the links provided in the Quick access section.

## Disclaimer

This is an independent academic project and is not affiliated with or endorsed by IceHRM.

The documentation is intended for educational purposes and is based on publicly available IceHRM documentation.

No live API requests were executed as part of this project. The example server URL, resource identifiers, response schemas, JSON examples, and error scenarios are illustrative and have not been validated against a live IceHRM API.

Official IceHRM documentation remains the primary source for production implementations.

## Author

**Beatriz Prieto Rodrigues**

TCLoc Master's programme – Technical Communication and Localization

University of Strasbourg

December 2026
