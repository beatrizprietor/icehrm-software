# IceHRM Recruitment API – Documentation Audit

## 1. Audit overview

| Information | Details |
| --- | --- |
| Product | IceHRM |
| Documentation area | Recruitment API |
| Audit type | Technical documentation and content gap analysis |
| Author | Beatriz Prieto Rodrigues |
| Final review date | 8 December 2026 |
| Academic programme | TCLoc Master's programme |
| Institution | University of Strasbourg |
| Audit status | Completed |

## 2. Audit objectives

This documentation audit evaluates the existing IceHRM Recruitment API documentation from the perspective of developers and HR technology integration specialists.

The main objective is to identify opportunities to improve the accessibility, usability, completeness, and organisation of the documentation.

The audit focuses on the Developer Experience (DX), particularly the ability of users to understand the API, configure their connection, prepare authenticated requests, retrieve recruitment data, and troubleshoot potential issues independently.

The findings informed the information architecture, topic selection, content development, and OpenAPI specification produced as part of this academic project.

## 3. Audit scope

The audit focuses on the publicly available IceHRM documentation related to API configuration, authentication, and recruitment operations.

### 3.1 Documentation reviewed

| Documentation | Purpose |
| --- | --- |
| [API Documentation](https://icehrm.com/docs/api-docs/) | General API conventions, base URLs, authentication, request formats, response formats, and HTTP status codes |
| [Authentication API](https://icehrm.com/docs/api-docs/authentication/) | Authentication methods, personal access tokens, and token management |
| [Recruitment API](https://icehrm.com/docs/api-docs/recruitment/) | Recruitment endpoints and resource retrieval |
| [Using REST API](https://icehrm.com/docs/api-sso/) | Entry point for deployment-specific API configuration guidance |

### 3.2 Endpoints within scope

The official Recruitment API documentation lists five read-only operations.

| HTTP method | Endpoint | Purpose |
| --- | --- | --- |
| GET | `/jobs` | Retrieve active job postings |
| GET | `/job/{id}` | Retrieve individual job posting details |
| GET | `/candidate/{id}` | Retrieve candidate information |
| GET | `/candidate/{id}/notes` | Retrieve candidate notes |
| GET | `/candidate/{id}/interviews` | Retrieve candidate interviews |

### 3.3 Out of scope

The following activities are outside the scope of this audit:

- Evaluation of the entire IceHRM API.
- Development or modification of API functionality.
- Source code analysis.
- Live API testing.
- Performance and security testing.
- Formal usability testing with representative users.
- Detailed evaluation of OAuth authentication workflows.

The audit evaluates the documentation rather than the technical implementation of the software.

## 4. Target audience

The primary audience consists of junior developers and HR technology integration specialists who need to retrieve recruitment data from IceHRM.

Technical HR administrators represent a secondary audience.

These users are expected to have a basic understanding of REST APIs, HTTP methods, and JSON, but may have limited experience with IceHRM.

Their main information needs include:

- Understanding the purpose and capabilities of the Recruitment API.
- Identifying the correct API base URL.
- Obtaining and using authentication credentials.
- Preparing valid API requests.
- Selecting appropriate recruitment endpoints.
- Understanding response structures and HTTP status codes.
- Identifying and resolving common issues.
- Handling candidate information responsibly.

## 5. Audit methodology

The audit follows a qualitative, task-oriented documentation review.

The existing documentation was evaluated against the information needs of the target audience and the steps involved in preparing a recruitment API integration.

### 5.1 Evaluation criteria

| Criterion | Description |
| --- | --- |
| Discoverability | How easily users can locate relevant information |
| Information architecture | How logically the content is organised |
| Conceptual clarity | How effectively technical concepts are explained |
| Procedural completeness | Whether users receive sufficient guidance to prepare and perform tasks |
| Technical completeness | Whether endpoints, parameters, headers, and responses are adequately described |
| Consistency | Whether terminology and technical conventions are aligned across documentation pages |
| Visual communication | Whether visual resources support technical understanding |
| Troubleshooting | Whether users can identify potential problems and appropriate next steps |
| Developer Experience | How effectively the documentation supports independent learning and integration |

### 5.2 Review process

The review was organised into five stages:

1. Identify the official documentation relevant to the Recruitment API.
2. Define the target audience and its main information needs.
3. Evaluate the documentation against the selected criteria.
4. Identify content gaps and prioritise documentation improvements.
5. Map the identified gaps to the documentation deliverables produced during the project.

### 5.3 Priority classification

Each identified gap is assigned a qualitative priority based on its potential impact on the user journey.

| Priority | Definition |
| --- | --- |
| High | May prevent users from preparing requests correctly or understanding essential technical requirements |
| Medium | May increase the effort required to understand, navigate, or use the documentation |
| Low | Represents an opportunity to improve presentation or supporting information |

These priorities reflect an editorial assessment rather than measured user behaviour.

## 6. Assessment of the existing documentation

### 6.1 Strengths

The existing IceHRM documentation provides a useful technical foundation for developers.

Its main strengths include:

- A dedicated API documentation section.
- Organisation of endpoints by functional area.
- Explicit identification of the five recruitment operations.
- General authentication and request conventions.
- Personal access token retrieval and reset guidance.
- General success and error response structures.
- Deployment-specific API configuration resources.
- A concise reference format suitable for experienced developers.

The existing documentation therefore provides essential technical information that can be retained and expanded.

The objective of this project is not to replace the official documentation, but to complement it with more structured, task-oriented, and accessible content.

### 6.2 Information architecture

Relevant information is distributed across several sections of the official documentation.

Developers preparing a recruitment integration may need to consult the general API overview, authentication documentation, deployment-specific guidance, and Recruitment API reference.

Although this organisation supports access to individual technical resources, it does not provide a dedicated learning path for developers approaching the Recruitment API for the first time.

A recruitment-specific information architecture could reduce the effort required to locate and connect these resources.

### 6.3 Conceptual documentation

The Recruitment API page identifies the available operations and their general purpose.

However, it provides limited conceptual context about how recruitment resources relate to one another or how external applications can use them.

Additional explanations of client-server communication, recruitment resources, and integration scenarios would support developers who are unfamiliar with IceHRM.

### 6.4 API configuration and authentication

The official documentation explains Bearer token authentication and provides instructions for accessing personal API credentials.

However, connection information is distributed across the API overview, authentication page, and deployment-specific guides.

The API overview and authentication documentation also describe the base URL using different path conventions.

Without access to a specific IceHRM installation, it is not possible to determine whether these differences reflect deployment configurations, product versions, or documentation inconsistencies.

A consolidated connection procedure should therefore direct users to retrieve the base URL displayed in their own IceHRM account rather than assume that one URL structure applies to every installation.

### 6.5 Task-oriented documentation

The Recruitment API reference identifies the available HTTP methods and endpoint paths.

However, it does not provide dedicated procedures that guide users through the complete process of preparing and sending each recruitment request.

For example, a developer retrieving job details needs to understand how to obtain a resource identifier, construct the request URL, include authentication credentials, and interpret the response.

Task-oriented documentation can bring these steps together in a consistent and reusable format.

### 6.6 API reference documentation

The existing Recruitment API page provides concise descriptions and successful HTTP response codes.

However, it does not provide detailed recruitment-specific response schemas, complete request examples, identifier types, or endpoint-specific error definitions.

These omissions may require developers to investigate additional resources or inspect actual API responses before implementing an integration.

The documentation enhancement project addresses the presentation and explanation of these elements where possible.

Where technical details cannot be established from the official documentation, the project identifies the limitations and provides explicitly illustrative examples.

### 6.7 Troubleshooting documentation

The general API documentation identifies common HTTP status codes and an error response format.

However, the Recruitment API page does not provide a dedicated troubleshooting workflow connecting potential errors to recruitment-specific requests.

Additional guidance could help developers investigate authentication failures, incorrect endpoint paths, invalid resource identifiers, and access restrictions.

### 6.8 Visual documentation

The reviewed API reference pages rely primarily on textual descriptions and code examples.

Additional diagrams could help explain:

- Communication between an external application and the API.
- The relationship between recruitment resources.
- The structure of an API request URL.
- Personal access token authentication.
- Path parameters.
- Secure handling of candidate information.
- Troubleshooting workflows.

Screenshots of the IceHRM interface can also help users understand the relationship between API resources and recruitment features.

## 7. Gap analysis

The following table summarises the main documentation gaps identified during the audit.

| ID | Documentation gap | Potential user impact | Priority |
| --- | --- | --- | --- |
| GAP-01 | Limited recruitment-specific conceptual explanations | Users may struggle to understand the API's purpose and resource relationships | Medium |
| GAP-02 | Fragmented API onboarding information | Users must consult multiple pages to prepare their integration | High |
| GAP-03 | Differences in base URL descriptions | Users may construct an incorrect request URL | High |
| GAP-04 | Authentication guidance not integrated into a recruitment-specific workflow | Users may encounter difficulties preparing authenticated requests | High |
| GAP-05 | No dedicated Recruitment API quick-start procedure | Users lack a clear starting point for preparing their first request | High |
| GAP-06 | Limited task-oriented recruitment documentation | Users must determine procedural steps independently | High |
| GAP-07 | Limited endpoint-specific technical reference information | Users may need additional investigation to understand identifiers and response structures | High |
| GAP-08 | Limited recruitment-specific troubleshooting guidance | Users may struggle to identify the cause of unsuccessful requests | High |
| GAP-09 | Limited visual explanations within the reviewed API reference pages | Technical concepts and workflows may require additional interpretation | Medium |

## 8. Documentation improvement strategy

Based on the audit findings, the documentation enhancement project adopts a structured, topic-based approach.

### 8.1 Information architecture

The new documentation is organised into four main sections:

| Section | Purpose |
| --- | --- |
| Overview | Introduce the Recruitment API and its main concepts |
| Getting Started | Guide users through connection, authentication, and request preparation |
| Recruitment Operations | Provide procedures for retrieving recruitment data |
| Reference | Provide structured endpoint information and troubleshooting guidance |

A dedicated Home page and a customised navigation sidebar provide access to the documentation topics and supporting developer resources.

### 8.2 Topic-based authoring

The documentation uses three topic types based on the templates provided for the academic assignment.

| Topic type | Purpose | Number of topics |
| --- | --- | --- |
| Concept | Explain technical concepts and resource relationships | 1 |
| Task | Guide users through specific procedures | 7 |
| Reference | Provide structured technical information | 2 |
| Total | | 10 |

This approach separates conceptual explanations, procedural guidance, and reference information according to user needs.

### 8.3 Technical examples

The enhanced documentation includes HTTP request examples, illustrative JSON responses, endpoint descriptions, and explanations of authentication and path parameters.

Examples use fictional resource identifiers and recruitment data.

The example server URL is not intended to represent a working IceHRM installation.

Resource-specific schemas and example responses are explicitly identified as illustrative where their exact structure cannot be established from the official documentation.

### 8.4 Visual communication

Custom SVG diagrams were created to explain technical concepts and procedures.

Screenshots from the official IceHRM documentation provide additional context about recruitment features and resources.

The visual resources are stored in the GitHub repository and referenced from the Wiki pages.

### 8.5 Interactive API documentation

An OpenAPI 3.0.3 specification was created for two recruitment endpoints:

- `GET /jobs`
- `GET /job/{id}`

The specification includes:

- Operation descriptions.
- Bearer token authentication.
- Path parameter documentation.
- HTTP response codes.
- Illustrative JSON examples.
- Reusable data schemas.
- Reusable error response definitions.

The specification is stored as a YAML file in the GitHub repository and can be visualised through Swagger UI.

This provides an additional reference format without requiring access to a live API.

## 9. Gap resolution matrix

The following matrix connects the identified documentation gaps to the deliverables produced during the project.

The status "Addressed" indicates that a documentation improvement has been implemented. It does not imply that the underlying API behaviour has been independently validated or that usability improvements have been measured.

| Gap ID | Documentation improvement | Related deliverable | Status |
| --- | --- | --- | --- |
| GAP-01 | Recruitment API concepts, integration scenarios, and resource diagrams | Topic 1 | Addressed |
| GAP-02 | Dedicated onboarding section and structured navigation | Topics 2–4, Wiki Home and Sidebar | Addressed |
| GAP-03 | Guidance on retrieving the deployment-specific base URL and constructing request URLs | Topic 2 | Addressed with technical limitations |
| GAP-04 | Dedicated personal access token authentication procedure and security guidance | Topic 3 | Addressed |
| GAP-05 | Step-by-step preparation of a first authenticated API request | Topic 4 | Addressed |
| GAP-06 | Dedicated procedures for retrieving jobs, candidates, interviews, and notes | Topics 5–8 | Addressed |
| GAP-07 | Structured endpoint reference, request examples, and illustrative OpenAPI schemas | Topic 9 and OpenAPI specification | Addressed with technical limitations |
| GAP-08 | HTTP status code explanations, troubleshooting scenarios, and decision flowchart | Topic 10 | Addressed with technical limitations |
| GAP-09 | Custom SVG diagrams and contextual interface screenshots | Visual resources and relevant Wiki topics | Addressed |

The remaining technical limitations concern information that cannot be confirmed without access to a live API or additional authoritative technical specifications.

## 10. Documentation deliverables

### 10.1 GitHub Wiki topics

| ID | Topic | Type |
| --- | --- | --- |
| T01 | [Understanding the IceHRM Recruitment API](https://github.com/beatrizprietor/icehrm-software/wiki/1.-Understanding-the-IceHRM-Recruitment-API) | Concept |
| T02 | [Configure Your IceHRM API Connection](https://github.com/beatrizprietor/icehrm-software/wiki/2.-Configure-Your-IceHRM-API-Connection) | Task |
| T03 | [Authenticate API Requests Using a Personal Access Token](https://github.com/beatrizprietor/icehrm-software/wiki/3.-Authenticate-API-Requests-Using-a-Personal-Access-Token) | Task |
| T04 | [Prepare Your First API Request](https://github.com/beatrizprietor/icehrm-software/wiki/4.-Prepare-Your-First-API-Request) | Task |
| T05 | [Retrieve Active Job Postings](https://github.com/beatrizprietor/icehrm-software/wiki/5.-Retrieve-Active-Job-Postings) | Task |
| T06 | [Retrieve Job Posting Details](https://github.com/beatrizprietor/icehrm-software/wiki/6.-Retrieve-Job-Posting-Details) | Task |
| T07 | [Retrieve Candidate Information](https://github.com/beatrizprietor/icehrm-software/wiki/7.-Retrieve-Candidate-Information) | Task |
| T08 | [Retrieve Candidate Interviews and Notes](https://github.com/beatrizprietor/icehrm-software/wiki/8.-Retrieve-Candidate-Interviews-and-Notes) | Task |
| T09 | [Recruitment API Endpoint Reference](https://github.com/beatrizprietor/icehrm-software/wiki/9.-Recruitment-API-Endpoint-Reference) | Reference |
| T10 | [API Error Codes and Troubleshooting Reference](https://github.com/beatrizprietor/icehrm-software/wiki/10.-API-Error-Codes-and-Troubleshooting-Reference) | Reference |

### 10.2 Supporting resources

| Resource | Link |
| --- | --- |
| Documentation Home | [GitHub Wiki](https://github.com/beatrizprietor/icehrm-software/wiki) |
| OpenAPI specification | [openapi.yaml](../swagger/openapi.yaml) |
| Interactive API documentation | [Swagger UI](https://petstore.swagger.io/?url=https%3A%2F%2Fraw.githubusercontent.com%2Fbeatrizprietor%2Ficehrm-software%2Fmain%2Fswagger%2Fopenapi.yaml) |
| Custom SVG diagrams | [Visual diagrams](../assets/diagrams/) |
| Interface screenshots | [Screenshots](../screenshots/) |
| Project overview | [README](../README.md) |

## 11. Before-and-after documentation comparison

The following comparison summarises the editorial and structural improvements introduced by the project.

| Evaluation area | Existing documentation | Enhanced documentation |
| --- | --- | --- |
| Information architecture | API resources organised by functional area | Dedicated recruitment learning path |
| Conceptual explanations | Concise descriptions of recruitment operations | Dedicated concept topic with integration scenarios and diagrams |
| API onboarding | Information distributed across several documentation sections | Structured connection, authentication, and request preparation procedures |
| Task guidance | Endpoint descriptions | Seven dedicated task topics |
| API reference | Concise recruitment endpoint descriptions and success codes | Structured reference covering all five documented recruitment endpoints |
| Request examples | Endpoint syntax and general API conventions | Complete illustrative recruitment request examples |
| Response examples | General response conventions | Recruitment-specific illustrative JSON examples |
| Troubleshooting | General HTTP status code information | Dedicated troubleshooting reference and decision flowchart |
| Visual communication | Primarily textual API reference | Custom diagrams and contextual interface screenshots |
| Interactive documentation | Text-based Recruitment API reference | Swagger UI documentation for two endpoints |
| Navigation | General product documentation navigation | Dedicated Home page, sidebar, and topic cross-references |

This comparison describes observable differences in documentation content and structure.

It does not represent the results of a formal usability study or demonstrate a measured improvement in developer productivity.

## 12. Limitations and remaining technical gaps

This audit and documentation enhancement project are subject to several limitations.

### 12.1 No live API access

No live IceHRM API requests were executed during the project.

Consequently, the exact runtime behaviour of the recruitment endpoints has not been independently verified.

### 12.2 Response schemas and identifiers

The reviewed Recruitment API documentation does not establish complete resource-specific response schemas or identifier types.

The JSON examples, numeric identifiers, and OpenAPI schemas produced for this project are illustrative.

They must not be interpreted as verified API contracts.

### 12.3 Endpoint-specific behaviour

The following technical details remain unverified:

- Exact response fields and data types.
- Required and optional response properties.
- Resource identifier formats.
- Endpoint-specific permission requirements.
- Filtering, sorting, and pagination capabilities.
- Rate limits.
- Endpoint-specific error responses.

The absence of these details from the reviewed documentation does not necessarily mean that the API does not support them.

### 12.4 Usability evaluation

No formal usability testing was conducted with representative developers or HR technology integration specialists.

The anticipated improvements in usability, discoverability, and Developer Experience are based on qualitative editorial assessment.

Further evaluation would be required to measure their actual impact.

### 12.5 Documentation maintenance

The enhanced documentation is based on publicly available IceHRM resources.

Future changes to the software, API, or official documentation may require updates to the Wiki topics, examples, diagrams, and OpenAPI specification.

Maintaining these resources in GitHub supports version control and future revisions.

## 13. Recommendations for future improvements

If the project were continued beyond its academic scope, the following activities would be recommended.

| Recommendation | Expected benefit | Priority |
| --- | --- | --- |
| Validate recruitment endpoints against a live IceHRM installation | Confirm actual API behaviour | High |
| Obtain authoritative response schemas | Replace illustrative schemas with verified API contracts | High |
| Verify endpoint-specific permissions and error responses | Improve integration and troubleshooting accuracy | High |
| Confirm deployment-specific configuration requirements | Reduce uncertainty around API connection procedures | High |
| Expand the OpenAPI specification to cover all five recruitment endpoints | Provide broader interactive API reference coverage | Medium |
| Conduct usability testing with junior developers | Identify navigation and comprehension issues | Medium |
| Establish a documentation maintenance process | Keep technical content aligned with future API changes | Medium |

These recommendations are outside the scope of the completed academic documentation enhancement project.

## 14. Conclusion

The documentation audit identified opportunities to improve the accessibility, organisation, procedural guidance, technical reference, and visual communication of the existing IceHRM Recruitment API documentation.

The enhancement project addresses these opportunities through a dedicated information architecture, ten structured documentation topics, custom visual resources, and an interactive OpenAPI specification.

The gap resolution matrix establishes traceability between the initial documentation findings and the improvements implemented.

The resulting documentation is designed to support developers throughout the process of understanding the Recruitment API, preparing authenticated requests, retrieving recruitment data, and investigating potential issues.

Although the project does not establish a fully verified API contract or demonstrate measured usability improvements, it provides a structured foundation for future documentation development and technical validation.

## 15. Sources

Official IceHRM documentation consulted for the audit:

- [IceHRM API Documentation](https://icehrm.com/docs/api-docs/)
- [IceHRM Authentication API](https://icehrm.com/docs/api-docs/authentication/)
- [IceHRM Recruitment API](https://icehrm.com/docs/api-docs/recruitment/)
- [IceHRM Using REST API](https://icehrm.com/docs/api-sso/)

Final source review: 8 December 2026.

---

This documentation audit was conducted as part of an independent academic project for the TCLoc Master's programme at the University of Strasbourg.

The project is not affiliated with or endorsed by IceHRM.

**Author:** Beatriz Prieto RodriguesAdd documentation audit and gap resolution analysis
