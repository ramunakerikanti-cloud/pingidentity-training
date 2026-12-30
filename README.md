# Ping Identity IAM Training -- 30-Day Curriculum

**Products and services:** PingFederate, PingDirectory, PingAccess,
PingOne, PingOne DaVinci, PingOne RiskProtect and PingOne Authorize\
**Duration:** 30 training days\
**Recommended delivery:** 3--4 hours per day, combining concepts,
instructor demonstrations, hands-on labs and troubleshooting\
**Audience:** IAM engineers, system administrators, security engineers,
application developers and technical consultants

> **Training goal:** By the end of the program, learners should be able
> to explain the Ping Identity ecosystem, configure core federation and
> directory capabilities, integrate authentication and MFA, protect web
> applications and APIs, and demonstrate an end-to-end IAM solution.

------------------------------------------------------------------------

## Curriculum at a glance

  Module         Days Focus
  ---------- -------- ------------------------------------------------
  Module 1       1--3 Ping Identity and PingFederate foundations
  
  Module 2      4--14 PingFederate implementation and administration
  
  Module 3     15--17 PingOne services and orchestration
  
  Module 4     18--24 LDAP and PingDirectory
  
  Module 5     25--29 PingAccess and application/API protection
  
  Module 6         30 Final assessment and demonstration

------------------------------------------------------------------------

# Module 1 -- Ping Identity and PingFederate Foundations

## Day 1 -- Introduction to Ping Identity Products and PingFederate

### Topics and subtopics

-   Identity and Access Management (IAM) fundamentals
    -   Identity, authentication, authorization and accounting
    -   Identity lifecycle and access governance concepts
    -   Single Sign-On (SSO), Multi-Factor Authentication (MFA) and
        federation
    -   Authentication versus authorization
-   Introduction to the Ping Identity ecosystem
    -   PingFederate
    -   PingDirectory and PingData products
    -   PingAccess
    -   PingOne platform and services
    -   PingID and PingOne MFA
    -   PingOne DaVinci, RiskProtect and Authorize
-   PingFederate overview
    -   Primary use cases and capabilities
    -   Identity Provider (IdP) and Service Provider (SP) roles
    -   OAuth 2.0 and OpenID Connect (OIDC) capabilities
    -   Deployment and integration scenarios
-   Common enterprise and customer IAM use cases
-   Product terminology and component relationships

### Hands-on tasks

1.  Explore the PingFederate administrative console.
2.  Identify the major configuration areas and navigation sections.
3.  Map a sample enterprise SSO use case to Ping products.
4.  Draw a high-level IAM architecture showing the browser, application,
    IdP, directory and access gateway.

### Expected outcome

Explain the role of each Ping product and identify where PingFederate
fits in an enterprise IAM architecture.

------------------------------------------------------------------------

## Day 2 -- Ping Identity Architecture and Deployments

### Topics and subtopics

-   Reference IAM architecture
    -   Users, browsers, applications, APIs and identity providers
    -   Authentication, federation and authorization flows
    -   Trust relationships and security boundaries
-   PingFederate architecture
    -   Administrative and runtime functions
    -   Runtime server and administrative console
    -   Engine nodes and clustering concepts
    -   Configuration and runtime responsibilities
-   Deployment models
    -   Standalone deployment
    -   Multi-node and clustered deployment
    -   Development, test, staging and production environments
    -   On-premises, cloud and container-based deployment considerations
-   Network and infrastructure requirements
    -   DNS, ports, firewalls and load balancers
    -   TLS certificates and trust stores
    -   Reverse proxies and network zones
-   High availability and resilience
    -   Load balancing and health checks
    -   Session and state considerations
    -   Disaster recovery concepts
-   Environment sizing, prerequisites and deployment planning

### Hands-on tasks

1.  Draw a logical and physical PingFederate deployment architecture.
2.  Identify the inbound and outbound network flows.
3.  Prepare a deployment checklist for a development environment.
4.  Document a sample multi-node deployment and its load-balancer
    requirements.

### Expected outcome

Describe PingFederate deployment models and identify the infrastructure
dependencies required for a reliable deployment.

------------------------------------------------------------------------

## Day 3 -- PingFederate Components Overview

### Topics and subtopics

-   PingFederate administrative console
-   Server configuration and system settings
-   Connection management
    -   IdP connections
    -   SP connections
    -   Browser SSO and protocol endpoints
-   Authentication components
    -   Authentication adapters
    -   Adapter instances and adapter contracts
    -   Authentication policy contracts
    -   Authentication policy selectors
-   Data integration
    -   Data stores
    -   LDAP and database connections
    -   Attribute sources and queries
-   Federation and token components
    -   Protocol and connection settings
    -   OAuth authorization server
    -   OAuth clients and scopes
    -   Access tokens, refresh tokens and ID tokens
    -   Token managers and mappings
-   Certificates, keys and signing configuration
-   Server logs, audit events and monitoring
-   Configuration backup and export/import concepts

### Hands-on tasks

1.  Explore the main PingFederate configuration sections.
2.  Identify the purpose of adapters, contracts, data stores and
    connections.
3.  Review a sample SAML connection and OAuth client configuration.
4.  Locate relevant server logs and identify common log categories.

### Expected outcome

Identify the purpose and relationship of the main PingFederate
components.

------------------------------------------------------------------------

# Module 2 -- PingFederate Implementation and Administration

## Day 4 -- Application Onboarding: SAML and OAuth Fundamentals

### Topics and subtopics

-   Application onboarding lifecycle
    -   Application requirements and protocol selection
    -   IdP-initiated versus SP-initiated SSO
    -   Application redirect URI and callback requirements
-   SAML fundamentals
    -   SAML roles and trust
    -   IdP, SP, assertion and metadata
    -   Basic SAML request and response flow
-   OAuth 2.0 fundamentals
    -   Roles: resource owner, client, authorization server and resource
        server
    -   Authorization endpoint and token endpoint
    -   Client registration
    -   Scopes and redirect URIs
-   Basic application onboarding in PingFederate
-   Selecting SAML, OAuth 2.0 or OIDC for an application
-   Basic testing with a browser and API client

### Hands-on tasks

1.  Gather onboarding requirements for a sample application.
2.  Register a basic OAuth client.
3.  Configure a basic SAML SP connection using supplied metadata.
4.  Test the basic flow and identify the relevant browser redirects.
5.  Record the protocol endpoints and required application parameters.

### Expected outcome

Understand the basic onboarding process and distinguish SAML federation
from OAuth-based delegated authorization.

------------------------------------------------------------------------

## Day 5 -- Data Store Integration and Authentication Policy Contracts

### Topics and subtopics

-   PingFederate data store concepts
-   Supported data source patterns
    -   LDAP directory
    -   Relational database
    -   Other supported external data sources
-   LDAP data store configuration
    -   Hostname, port and connection security
    -   Bind DN and bind credentials
    -   Base DN and search scope
    -   Connection testing
-   Authentication adapters
    -   HTML Form Adapter
    -   LDAP Authentication Adapter
    -   Adapter configuration and instance management
-   Attribute retrieval and mapping
    -   LDAP search filters
    -   Attribute sources
    -   Attribute queries
    -   Attribute contract fulfilment
-   Authentication policy contracts
    -   Contract attributes
    -   Adapter-to-contract mapping
    -   Contract fulfilment and mapping
    -   Reuse of authentication context across policies
-   Data store connectivity and troubleshooting

### Hands-on tasks

1.  Configure an LDAP data store connection.
2.  Test connectivity and bind authentication.
3.  Configure an LDAP authentication adapter.
4.  Retrieve user attributes from the directory.
5.  Create an authentication policy contract and map adapter attributes
    to it.

### Expected outcome

Connect PingFederate to an identity source and understand how
authentication and user attributes are represented in policy contracts.

------------------------------------------------------------------------

## Day 6 -- Authentication Policy Design and Implementation

### Topics and subtopics

-   Authentication policy architecture
-   Policy tree components
    -   Start node
    -   Authentication sources
    -   Policy contracts
    -   Selectors and decision points
    -   Success and failure paths
-   Authentication policy design
    -   Primary authentication
    -   Conditional authentication
    -   Step-up authentication
    -   Multi-factor authentication paths
    -   Authentication context and policy reuse
-   Policy selectors and conditions
    -   User attributes
    -   Authentication source
    -   Requested application or connection
    -   Group or role information where available
-   Policy contract mapping
-   Failure handling and fallback paths
-   Policy testing, debugging and troubleshooting

### Hands-on tasks

1.  Design a policy tree for a customer portal.
2.  Configure a primary authentication path.
3.  Add a conditional branch based on a user or application attribute.
4.  Add a second authentication path for step-up authentication.
5.  Test success, failure and fallback scenarios.
6.  Document the policy tree and its decision points.

### Expected outcome

Design and implement authentication policies that support multiple
authentication paths and conditional access requirements.

------------------------------------------------------------------------

## Day 7 -- SAML Application Onboarding: Deep Dive

### Topics and subtopics

-   SAML 2.0 architecture and message flow
-   SAML IdP and SP connection configuration
-   SP metadata and IdP metadata
-   Metadata import and export
-   Entity ID and Assertion Consumer Service (ACS) URL
-   SAML bindings
    -   HTTP-Redirect
    -   HTTP-POST
-   SAML requests and responses
    -   AuthnRequest
    -   Response
    -   Assertion
    -   Conditions and audience restrictions
-   Subject and NameID configuration
-   Attribute contract and attribute mapping
-   Assertion signing and encryption
-   Signing and decryption certificates
-   Single Logout (SLO) concepts and configuration
-   RelayState and destination validation
-   SAML troubleshooting
    -   Invalid signature
    -   Audience mismatch
    -   ACS URL mismatch
    -   Expired assertion
    -   NameID and attribute mapping issues

### Hands-on tasks

1.  Create a SAML IdP connection.
2.  Import SP metadata or configure an SP connection manually.
3.  Configure NameID and attribute mappings.
4.  Configure assertion signing and certificate settings.
5.  Test SP-initiated SSO.
6.  Inspect a SAML response using a SAML browser-tracing tool.
7.  Troubleshoot a deliberately misconfigured SAML connection.

### Expected outcome

Independently onboard and troubleshoot a SAML application.

------------------------------------------------------------------------

## Day 8 -- OAuth 2.0 and OpenID Connect: Deep Dive

### Topics and subtopics

-   OAuth 2.0 architecture and terminology
-   OAuth roles and endpoints
-   Grant types and use cases
    -   Authorization Code
    -   Authorization Code with PKCE
    -   Client Credentials
    -   Refresh Token
    -   Other flows where supported and appropriate
-   OAuth client configuration
    -   Client ID and client authentication
    -   Redirect URI
    -   Scopes
    -   Grant types
    -   Token endpoint authentication
-   OpenID Connect fundamentals
    -   Authentication layer over OAuth 2.0
    -   Discovery document
    -   UserInfo endpoint
    -   ID token and claims
-   Token concepts
    -   Access token
    -   Refresh token
    -   ID token
    -   JWT structure and claims
    -   Token lifetime and revocation considerations
-   JWKS and signature validation
-   Scope and claim mapping
-   Consent and authorization considerations
-   OAuth/OIDC troubleshooting
    -   Invalid redirect URI
    -   Invalid client
    -   Unsupported grant type
    -   Invalid scope
    -   Token validation failure

### Hands-on tasks

1.  Register a confidential OAuth client.
2.  Implement Authorization Code with PKCE.
3.  Implement Client Credentials for a service-to-service use case.
4.  Configure scopes and token claims.
5.  Retrieve and inspect the OIDC discovery document.
6.  Validate an ID token using the published JWKS.
7.  Test refresh-token behaviour where enabled.

### Expected outcome

Configure and troubleshoot common OAuth 2.0 and OIDC integration
patterns.

------------------------------------------------------------------------

## Day 9 -- External Identity Provider Integration: Microsoft Entra ID or Keycloak

### Topics and subtopics

-   Identity federation and external IdP concepts
-   Trust establishment between PingFederate and an external IdP
-   Integration protocol selection
    -   SAML 2.0
    -   OpenID Connect
-   Microsoft Entra ID integration overview
    -   Enterprise application registration
    -   SAML or OIDC configuration
    -   Identifier, reply URL and claims
    -   Certificate and metadata exchange
-   Keycloak integration overview
    -   Realm and client configuration
    -   Identity provider configuration
    -   Client scopes and protocol mappers
    -   OIDC or SAML trust configuration
-   PingFederate IdP connection configuration
-   Attribute and identity mapping
-   Subject identifier and account matching
-   Authentication policy integration
-   Federated login testing and troubleshooting

### Hands-on tasks

1.  Select Microsoft Entra ID or Keycloak as the external IdP.
2.  Configure the external IdP application or client.
3.  Establish SAML or OIDC trust with PingFederate.
4.  Configure the PingFederate connection.
5.  Map subject and user attributes.
6.  Integrate the external IdP into an authentication policy.
7.  Test login and troubleshoot a claim or redirect mismatch.

### Expected outcome

Integrate an external identity provider with PingFederate and understand
the trust and attribute-mapping requirements.

------------------------------------------------------------------------

## Day 10 -- Customer Authentication Implementation

### Topics and subtopics

-   Customer Identity and Access Management (CIAM) fundamentals
-   Workforce IAM versus customer IAM
-   Customer identity lifecycle
    -   Registration
    -   Authentication
    -   Profile management
    -   Account recovery
    -   Deactivation and deletion
-   Customer authentication architecture
-   Authentication methods
    -   Username and password
    -   Federated social or enterprise identity
    -   Passwordless concepts where supported
    -   MFA and step-up authentication
-   Customer identity data sources
-   Authentication policy design for customer journeys
-   User attribute and claims mapping
-   Session management and logout
-   Customer SSO across applications
-   Account linking and identity correlation concepts
-   Security and user experience considerations

### Hands-on tasks

1.  Define a customer login and registration journey.
2.  Configure a customer authentication source.
3.  Map customer attributes into a policy contract.
4.  Design a recovery or step-up authentication path.
5.  Configure an OIDC application for the customer portal.
6.  Test login, logout and session behaviour.

### Expected outcome

Design a customer authentication journey and implement its core
federation and policy components.

------------------------------------------------------------------------

## Day 11 -- MFA Integration: PingOne, PingID and PingOne MFA

### Topics and subtopics

-   MFA fundamentals and architecture
-   Authentication factors
    -   Something you know
    -   Something you have
    -   Something you are
-   Product overview and distinctions
    -   PingID
    -   PingOne
    -   PingOne MFA
-   Integration architecture and supported integration patterns
-   MFA enrollment and user registration
-   MFA authentication and challenge flows
-   PingFederate authentication policy integration
-   Step-up authentication
-   Risk-aware authentication concepts
-   Device and factor management
-   MFA recovery and fallback
-   MFA troubleshooting and audit events

### Hands-on tasks

1.  Review the selected MFA product's prerequisites and integration
    method.
2.  Configure the required trust or application integration.
3.  Connect the MFA capability to a PingFederate authentication policy.
4.  Test MFA enrollment and authentication using an entitled lab tenant.
5.  Configure a step-up path for a protected application.
6.  Test MFA failure, recovery and fallback scenarios.

### Expected outcome

Explain the differences between PingID, PingOne and PingOne MFA and
implement an appropriate MFA integration supported by the lab
environment and subscription.

------------------------------------------------------------------------

## Day 12 -- User Provisioning Using SCIM and Just-in-Time (JIT)

### Topics and subtopics

-   Identity provisioning fundamentals
-   SCIM 2.0 architecture
    -   Service Provider and client roles
    -   SCIM resources and schemas
    -   Users and Groups endpoints
    -   Filtering and pagination
-   SCIM operations
    -   Create
    -   Read
    -   Replace and update
    -   Delete and deactivate
-   Authentication and authorization for SCIM APIs
-   User lifecycle and group provisioning
-   Just-in-Time (JIT) provisioning concepts
-   JIT provisioning during federated authentication
-   Attribute mapping and identity correlation
-   Duplicate account and matching considerations
-   SCIM versus JIT provisioning
-   Provisioning logs and troubleshooting

### Hands-on tasks

1.  Inspect SCIM endpoint and schema documentation for the selected
    provisioning target.
2.  Configure a SCIM client or provisioning integration where supported.
3.  Create and update a test user through SCIM.
4.  Test group membership provisioning if supported.
5.  Implement or demonstrate JIT account creation through a federated
    login flow.
6.  Compare SCIM and JIT behaviour.
7.  Test deactivation and account-matching scenarios.

### Expected outcome

Explain and demonstrate the differences between lifecycle-driven SCIM
provisioning and authentication-triggered JIT provisioning.

------------------------------------------------------------------------

## Day 13 -- PingFederate Configuration Management and Upgrades

### Topics and subtopics

-   PingFederate configuration administration
-   Configuration export and import
-   Configuration promotion between environments
    -   Development
    -   QA
    -   Staging
    -   Production
-   Configuration backup and restore
-   Certificates and key management
    -   Certificate creation and import
    -   Keystores and truststores
    -   Certificate renewal and replacement
-   Administrative access and role management
-   Configuration consistency and change control
-   Upgrade planning
    -   Version compatibility
    -   Supported upgrade paths
    -   Plugin and adapter compatibility
    -   Database and infrastructure dependencies
-   Upgrade preparation and execution concepts
-   Rollback and recovery planning
-   Post-upgrade validation
-   Logging and troubleshooting

### Hands-on tasks

1.  Export a PingFederate configuration.
2.  Review the configuration package and identify environment-specific
    settings.
3.  Import configuration into a separate lab environment where
    available.
4.  Document certificate and keystore dependencies.
5.  Prepare an upgrade checklist using the documentation for the target
    version.
6.  Create a rollback and post-upgrade validation plan.

### Expected outcome

Manage PingFederate configuration changes and prepare a controlled
upgrade with backup, compatibility and rollback considerations.

------------------------------------------------------------------------

## Day 14 -- PingAccess Integration with PingFederate

### Topics and subtopics

-   PingAccess and PingFederate integration architecture
-   Responsibilities of the identity provider and access gateway
-   Authentication and authorization flow
-   OIDC-based integration concepts
-   Trust and client configuration
-   Token and identity context
-   Application and resource protection overview
-   Session and logout considerations
-   Header and identity mapping concepts
-   End-to-end integration troubleshooting

### Hands-on tasks

1.  Review PingAccess and PingFederate integration prerequisites.
2.  Configure the required OIDC client and trust settings.
3.  Configure the PingFederate authentication integration in PingAccess.
4.  Configure a sample protected application.
5.  Test the authentication redirect and callback.
6.  Validate the authenticated identity and access result.
7.  Troubleshoot a deliberately incorrect client or redirect
    configuration.

### Expected outcome

Integrate PingAccess with PingFederate and demonstrate authenticated
access to a protected application.

------------------------------------------------------------------------

# Module 3 -- PingOne Platform and Services

## Day 15 -- Introduction to PingOne and Its Services

### Topics and subtopics

-   PingOne platform overview
-   Cloud IAM and identity service concepts
-   PingOne environment and organization concepts
-   Tenant and environment administration
-   Identity and user management
-   Application and connection management
-   Authentication and authorization capabilities
-   PingOne services overview
    -   PingOne MFA
    -   PingOne DaVinci
    -   PingOne RiskProtect
    -   PingOne Authorize
    -   Directory and identity capabilities where licensed
-   Application integration options
-   API and developer resources
-   Administration, roles and permissions
-   Licensing, entitlements and service availability considerations

### Hands-on tasks

1.  Explore an authorized PingOne lab environment.
2.  Identify the environment and administration sections.
3.  Review available services and application configuration areas.
4.  Create or inspect a test application where permitted.
5.  Document the services available in the training tenant.

### Expected outcome

Navigate PingOne and explain the purpose of its major services and
administration concepts.

------------------------------------------------------------------------

## Day 16 -- SSO Design and Implementation Using PingOne Services

### Topics and subtopics

-   SSO architecture using PingOne
-   Application integration patterns
-   SAML and OIDC application integration
-   Application registration and configuration
-   Identity provider and service provider relationships
-   Redirect URIs and callback URLs
-   Authentication policies and user journeys
-   User and group assignment
-   Attribute and claims mapping
-   Session and logout behaviour
-   MFA integration considerations
-   Application access testing and troubleshooting

### Hands-on tasks

1.  Design an SSO architecture for two sample applications.
2.  Register a test application in PingOne.
3.  Configure SAML or OIDC based on the application use case.
4.  Configure user access and required claims.
5.  Test SSO between the user and application.
6.  Test logout and common failure cases.

### Expected outcome

Design and implement an SSO integration using the PingOne services
available in the lab tenant.

------------------------------------------------------------------------

## Day 17 -- PingOne DaVinci, PingOne RiskProtect and PingOne Authorize Fundamentals

### Topics and subtopics

-   PingOne DaVinci
    -   Orchestration concepts
    -   Flows and flow execution
    -   Connectors and integrations
    -   Decisions, branching and user journeys
    -   Reusable flow components
    -   Error handling and testing
-   PingOne RiskProtect
    -   Risk-based authentication concepts
    -   Risk signals and contextual information
    -   Risk evaluation and outcomes
    -   Adaptive authentication use cases
    -   Integration with authentication journeys
-   PingOne Authorize
    -   Authorization fundamentals
    -   Policy-based authorization concepts
    -   Subject, resource, action and context
    -   Policy evaluation
    -   Authorization decisions and enforcement
-   Product responsibilities and integration boundaries
-   Licensing and feature availability

### Hands-on tasks

1.  Explore a sample DaVinci flow.
2.  Build or modify a basic orchestration flow in an entitled lab
    tenant.
3.  Identify where a risk evaluation can influence an authentication
    journey.
4.  Review a sample authorization policy and its inputs.
5.  Demonstrate an allow/deny authorization decision where the service
    is available.

### Expected outcome

Explain how orchestration, risk evaluation and authorization can
complement federation and authentication.

------------------------------------------------------------------------

# Module 4 -- LDAP and PingDirectory

## Day 18 -- LDAP and Directory Fundamentals

### Topics and subtopics

-   Directory services and LDAP architecture
-   LDAP data model
    -   Entries
    -   Attributes
    -   Object classes
    -   Distinguished Name (DN)
    -   Relative Distinguished Name (RDN)
-   Directory Information Tree (DIT)
-   Schema and attribute types
-   Common LDAP operations
    -   Bind
    -   Search
    -   Add
    -   Modify
    -   Delete
    -   ModifyDN
-   LDAP filters and search scope
-   LDAP authentication and authorization concepts
-   LDAPS and StartTLS
-   Directory access controls
-   LDAP tools and command-line utilities

### Hands-on tasks

1.  Draw a sample directory information tree.
2.  Create sample LDAP entries using an LDAP utility.
3.  Perform bind and search operations.
4.  Add, modify and delete test entries.
5.  Write LDAP filters for users and groups.
6.  Compare LDAP and LDAPS connectivity.

### Expected outcome

Understand LDAP structure and perform common directory operations.

------------------------------------------------------------------------

## Day 19 -- PingDirectory Deployment

### Topics and subtopics

-   PingDirectory architecture and capabilities
-   Deployment prerequisites
-   Installation and deployment options
-   Server instance configuration
-   Base DN and suffix configuration
-   Ports and network connectivity
-   Administrative users and access
-   Initial directory configuration
-   Schema management
-   TLS certificates and secure connections
-   Directory initialization
-   Service startup, shutdown and status checks
-   Deployment logs and troubleshooting

### Hands-on tasks

1.  Prepare a Linux lab host or supported deployment environment.
2.  Install or deploy PingDirectory using the selected supported method.
3.  Configure a base DN.
4.  Create an administrative account.
5.  Configure secure LDAP connectivity.
6.  Verify service health and perform basic LDAP operations.

### Expected outcome

Deploy and initialize a PingDirectory instance in a supported lab
environment.

------------------------------------------------------------------------

## Day 20 -- Introduction to PingDataConsole, PingDataProxy, PingDataSync and LDAP Gateway

### Topics and subtopics

-   PingData product family overview
-   PingDataConsole
    -   Administration and monitoring overview
    -   Server and topology visibility
    -   Configuration and operational views
-   PingDataProxy
    -   Proxy architecture
    -   Routing and backend directory concepts
    -   Load distribution and directory abstraction
    -   Proxy deployment use cases
-   PingDataSync
    -   Data synchronization architecture
    -   Source and destination concepts
    -   Synchronization pipelines and mappings
    -   Change detection and synchronization status
-   LDAP Gateway
    -   Gateway architecture and purpose
    -   LDAP client and backend integration concepts
    -   Protocol and access considerations
-   Product deployment relationships
-   Licensing and supported-version considerations

### Hands-on tasks

1.  Explore PingDataConsole if available in the lab.
2.  Draw a PingDataProxy architecture with two backend directories.
3.  Document a sample PingDataSync source-to-destination mapping.
4.  Explain an LDAP Gateway request path.
5.  Identify which product is appropriate for a given directory use
    case.

### Expected outcome

Explain the purpose and architecture of the PingData components and
distinguish their responsibilities.

------------------------------------------------------------------------

## Day 21 -- Applications and Virtual Hosts

### Topics and subtopics

-   Application access architecture in PingAccess
-   Application onboarding concepts
-   Application types and destination configuration
-   Virtual hosts
    -   Hostname and port
    -   HTTPS and certificate requirements
    -   Host header and routing considerations
-   Site and application relationships
-   Protected and unprotected resources
-   Context paths and resource matching
-   Reverse proxy concepts
-   DNS and load-balancer considerations
-   Application connectivity troubleshooting

### Hands-on tasks

1.  Identify a sample backend web application.
2.  Define its application destination.
3.  Plan a virtual host and DNS entry.
4.  Identify protected resource paths.
5.  Draw the browser-to-PingAccess-to-application request flow.

### Expected outcome

Understand how applications and virtual hosts are represented in
PingAccess and how requests are routed to backend applications.

------------------------------------------------------------------------

## Day 22 -- User and Group Management

### Topics and subtopics

-   PingDirectory user and group data model
-   User entries and required attributes
-   Group types and membership models
-   Static and dynamic group concepts
-   User creation and modification
-   Password management
-   Account status and lifecycle
-   Group membership management
-   LDAP filters for users and groups
-   Administrative and delegated access
-   Access control instructions (ACIs)
-   Password policies and account lockout
-   User and group troubleshooting

### Hands-on tasks

1.  Create users in the people organizational unit.
2.  Create groups in the groups organizational unit.
3.  Add and remove group members.
4.  Modify user attributes and passwords.
5.  Configure a password policy.
6.  Apply and test an access control rule.
7.  Verify user and group search results.

### Expected outcome

Manage directory users and groups and apply appropriate access controls.

------------------------------------------------------------------------

## Day 23 -- Directory Replication

### Topics and subtopics

-   Replication fundamentals
-   Replication topology and components
-   Replication between directory instances
-   Replication domains and agreements
-   Initialization and synchronization
-   Replication status and monitoring
-   Replication conflicts and resolution concepts
-   Network and certificate dependencies
-   High availability and multi-site considerations
-   Replication troubleshooting

### Hands-on tasks

1.  Deploy or prepare two PingDirectory instances.
2.  Configure the supported replication topology.
3.  Initialize replication.
4.  Create and modify a user on one instance.
5.  Verify changes on the second instance.
6.  Review replication status and logs.
7.  Simulate and troubleshoot a replication connectivity issue.

### Expected outcome

Configure and validate replication between PingDirectory instances in a
lab environment.

------------------------------------------------------------------------

## Day 24 -- Backup and Recovery

### Topics and subtopics

-   Directory backup and restore concepts
-   Backup planning and retention
-   Full and incremental backup concepts where supported
-   Backup storage and access permissions
-   Restore prerequisites
-   Recovery planning
-   Configuration backup versus directory data backup
-   Recovery validation
-   Disaster recovery considerations
-   Backup and restore troubleshooting

### Hands-on tasks

1.  Create a directory backup using the supported utility.
2.  Verify backup completion and output.
3.  Document backup storage and retention.
4.  Perform a restore exercise in an isolated lab environment.
5.  Validate restored entries and directory availability.
6.  Prepare a recovery checklist.

### Expected outcome

Perform and validate a PingDirectory backup and recovery exercise.

------------------------------------------------------------------------

# Module 5 -- PingAccess and Application/API Protection

## Day 25 -- PingAccess Architecture and Features

### Topics and subtopics

-   PingAccess overview and use cases
-   Web access management concepts
-   Reverse proxy architecture
-   PingAccess components
    -   Administrative functions
    -   Engine and runtime processing
    -   Clustering and deployment considerations
-   Request processing lifecycle
-   Applications, sites and virtual hosts
-   Protected resources and access policies
-   Identity provider integration
-   Token validation and identity context
-   Identity mapping and HTTP headers
-   Session management
-   Logging, monitoring and troubleshooting
-   High availability and load balancing concepts

### Hands-on tasks

1.  Explore the PingAccess administrative interface.
2.  Identify the major configuration objects.
3.  Draw the PingAccess request-processing architecture.
4.  Identify the relationship between applications, sites, virtual hosts
    and resources.
5.  Review sample access and audit logs.

### Expected outcome

Explain PingAccess architecture and describe how it protects web
applications and APIs.

------------------------------------------------------------------------

## Day 26 -- Web Application Onboarding

### Topics and subtopics

-   Web application onboarding workflow
-   Backend application destination
-   Application and site configuration
-   Virtual host configuration
-   Protected resource configuration
-   Resource matching and path rules
-   Authentication requirements
-   Unprotected and protected resources
-   HTTPS and TLS configuration
-   DNS and load-balancer integration
-   Application health and connectivity
-   Reverse proxy troubleshooting

### Hands-on tasks

1.  Deploy or identify a sample web application.
2.  Configure the backend application destination.
3.  Configure a PingAccess site and virtual host.
4.  Add protected resource paths.
5.  Configure the authentication requirement.
6.  Access the application through PingAccess.
7.  Troubleshoot a backend connectivity or hostname issue.

### Expected outcome

Onboard a web application behind PingAccess and validate protected
access.

------------------------------------------------------------------------

## Day 27 -- PingFederate Integration

### Topics and subtopics

-   PingFederate and PingAccess integration architecture
-   Identity provider and access gateway responsibilities
-   OIDC trust configuration
-   OAuth client configuration
-   Redirect and callback configuration
-   Client authentication
-   Token validation
-   Signing keys and JWKS
-   Authentication context and identity attributes
-   Identity mapping and HTTP headers
-   Session and logout considerations
-   Integration troubleshooting

### Hands-on tasks

1.  Configure the required PingFederate OIDC client.
2.  Configure PingAccess to use PingFederate for authentication.
3.  Validate redirect and callback settings.
4.  Test user authentication.
5.  Verify token and identity information.
6.  Troubleshoot an invalid client, redirect URI or token configuration.

### Expected outcome

Establish and troubleshoot the PingFederate-to-PingAccess authentication
integration.

------------------------------------------------------------------------

## Day 28 -- Configure Application Authorization

### Topics and subtopics

-   Authentication versus authorization in PingAccess
-   Access control and policy evaluation
-   Application and resource-level policies
-   Identity attributes and group membership
-   Role-based access control (RBAC)
-   Attribute-based access control (ABAC) concepts
-   Policy conditions and evaluation
-   Header and identity mapping
-   Access denied behaviour
-   Policy testing and troubleshooting
-   Least privilege and secure access design

### Hands-on tasks

1.  Define roles for a sample customer application.
2.  Configure access policies for different resource paths.
3.  Map identity attributes or group information to policy inputs.
4.  Allow access to authorized users.
5.  Deny access to unauthorized users.
6.  Test policy behaviour using multiple accounts.
7.  Review access logs and document policy decisions.

### Expected outcome

Implement and test application authorization policies using identity
context and resource requirements.

------------------------------------------------------------------------

## Day 29 -- Configure API Protection

### Topics and subtopics

-   API security fundamentals
-   API gateway and reverse proxy concepts
-   API resource onboarding
-   OAuth 2.0 access tokens
-   Bearer token handling
-   JWT structure and validation
-   Token signature and key validation
-   Issuer and audience validation
-   Scope-based access control
-   Token expiration and rejection
-   API resource policies
-   Identity and header mapping
-   CORS and HTTPS considerations
-   API security troubleshooting

### Hands-on tasks

1.  Register or configure a sample API application.
2.  Define protected API resource paths.
3.  Configure the appropriate token validation integration.
4.  Test a valid access token.
5.  Test expired and invalid tokens.
6.  Test scope and authorization failures.
7.  Verify that unauthorized requests are rejected.
8.  Document the API request and response flow.

### Expected outcome

Protect an API using OAuth access tokens and PingAccess policies.

------------------------------------------------------------------------

# Module 6 -- Final Assessment and Demonstration

## Day 30 -- Final Assessment and Demonstration

### Topics and subtopics

-   Review of Ping Identity product architecture
-   PingFederate configuration and federation
-   SAML and OIDC application onboarding
-   OAuth 2.0 flows and token validation
-   Authentication policy design
-   External IdP and MFA integration
-   SCIM and JIT provisioning
-   PingOne services and orchestration
-   LDAP and PingDirectory administration
-   Directory replication and recovery
-   PingAccess application onboarding
-   Application authorization and API protection
-   End-to-end troubleshooting and security validation

### Final hands-on project

**Project title: Enterprise Customer Access Management Platform**

Build an integrated customer access solution using the products and
services available in the lab.

#### Reference architecture

``` text
                         +----------------------+
                         |    Customer User     |
                         |      Browser         |
                         +----------+-----------+
                                    |
                                    | HTTPS
                                    v
                         +----------------------+
                         |   Customer Portal    |
                         +----------+-----------+
                                    |
                                    | Authentication redirect
                                    v
                         +----------------------+
                         |    PingFederate      |
                         |                      |
                         | - Authentication     |
                         | - Federation         |
                         | - OAuth / OIDC       |
                         | - Token Service      |
                         +----+------------+----+
                              |            |
                    LDAP      |            | External federation
                              v            v
                    +----------------+  +------------------+
                    | PingDirectory  |  | External IdP     |
                    | Users / Groups |  | Entra ID/Keycloak|
                    +----------------+  +------------------+

                              |
                              | MFA when required
                              v
                    +----------------------+
                    | PingOne / PingID /   |
                    | PingOne MFA          |
                    +----------------------+

                                    |
                                    | OAuth/OIDC tokens
                                    v
                         +----------------------+
                         |     PingAccess       |
                         |                      |
                         | - Token Validation   |
                         | - Access Policies    |
                         | - Identity Mapping   |
                         +----------+-----------+
                                    |
                                    | Authorized request
                                    v
                         +----------------------+
                         | Backend Applications |
                         | and APIs             |
                         +----------------------+
```

#### Project implementation tasks

1.  Create or identify customer and administrator identities in
    PingDirectory.
2.  Configure PingFederate to authenticate users against the directory.
3.  Configure an external identity provider using Entra ID or Keycloak.
4.  Implement SAML or OIDC federation for an application.
5.  Configure an OAuth/OIDC client for the Customer Portal.
6.  Integrate MFA into the authentication journey.
7.  Demonstrate SCIM or JIT provisioning.
8.  Configure PingAccess to use PingFederate for authentication.
9.  Protect the Customer Portal and backend API.
10. Implement role-based access policies.
11. Test successful authentication and authorized access.
12. Test invalid tokens, unauthorized users and policy failures.
13. Present the architecture, configuration and troubleshooting results.

### Assessment criteria

  Assessment area                                     Suggested weight
  ------------------------------------------------- ------------------
  IAM and Ping architecture fundamentals                           10%
  PingFederate configuration and federation                        25%
  PingOne services and integration                                 10%
  LDAP and PingDirectory administration                            20%
  PingAccess and API protection                                    20%
  Final project demonstration and troubleshooting                  15%
  **Total**                                                   **100%**

### Expected outcome

Demonstrate an integrated IAM solution and explain the role of each
component, the authentication and authorization flows, and the
troubleshooting approach.

------------------------------------------------------------------------

# Recommended Training Lab Requirements

## Software and infrastructure

  ---------------------------------------------------------------------
  Component                          Recommended lab setup
  ---------------------------------- ----------------------------------
  PingFederate                       One development instance

  PingDirectory                      One instance initially; two for
                                     replication labs

  PingAccess                         Admin and engine/runtime
                                     components as required by the
                                     selected deployment

  PingOne                            Authorized training tenant with
                                     relevant service entitlements

  External IdP                       Keycloak or Microsoft Entra ID
                                     test tenant

  MFA                                PingID or PingOne MFA entitlement
                                     and test users

  Client application                 Sample Customer Portal

  Backend API                        Sample REST API

  OS                                 Supported Linux distribution

  Testing tools                      Browser, Postman, curl, LDAP
                                     utilities and SAML tracing
                                     extension
  ---------------------------------------------------------------------

## Important lab preparation notes

-   Confirm product versions and compatibility before installation.
-   Use the official documentation for the exact product release being
    taught.
-   Confirm licensing and tenant entitlements for PingOne services, MFA,
    DaVinci, RiskProtect and Authorize.
-   Use non-production identities and test credentials only.
-   Do not expose administrative consoles or LDAP ports directly to the
    public internet.
-   Use TLS for production-like authentication and directory exercises.
-   Keep environment-specific URLs, certificates and credentials in
    secure configuration rather than embedding them in training scripts.
-   Some product capabilities and integration methods vary by release
    and subscription; validate them before presenting a lab as
    universally available.

------------------------------------------------------------------------

# Student Deliverables

By the end of the 30-day program, each learner should submit:

1.  Ping Identity ecosystem architecture diagram.
2.  PingFederate deployment and component notes.
3.  SAML IdP/SP onboarding configuration and test evidence.
4.  OAuth 2.0/OIDC client configuration and token validation evidence.
5.  Authentication policy tree diagram.
6.  External IdP integration documentation.
7.  MFA integration and test results.
8.  SCIM/JIT provisioning workflow.
9.  PingDirectory DIT, user and group configuration.
10. Directory replication and backup/recovery test evidence.
11. PingAccess application and virtual host configuration.
12. Application authorization and API protection test results.
13. Final end-to-end architecture and project demonstration.

------------------------------------------------------------------------

# Suggested Daily Training Format

  Activity                                 Duration
  --------------------------------- ---------------
  Concepts and architecture              45 minutes
  Instructor demonstration               45 minutes
  Hands-on lab                           90 minutes
  Review, Q&A and troubleshooting        30 minutes
  **Total**                           **3.5 hours**

**Instructor recommendation:** Use one continuous Customer Portal
scenario across the 30 days. Start with basic federation, add
directory-backed authentication, introduce external IdP and MFA, then
add provisioning and PingAccess protection. This helps learners
understand how the products work together rather than learning each
product in isolation.

------------------------------------------------------------------------

# Expanded Instructor Guide and Daily Validation Criteria

This section adds measurable learning objectives, practical validation
checkpoints, troubleshooting exercises and learner deliverables. Use it
with the day-by-day syllabus above.

## 1. Course prerequisites

Learners should ideally have:

-   Basic networking knowledge: DNS, TCP/IP, ports, HTTP and HTTPS.
-   Familiarity with Linux command-line operations and service
    management.
-   Basic understanding of web applications, REST APIs and JSON.
-   Basic knowledge of authentication, authorization and TLS
    certificates.
-   Familiarity with browser developer tools and an API client such as
    Postman or `curl`.

Prior IAM product experience is helpful but not mandatory. Explain
unfamiliar protocol concepts before asking learners to configure them.

## 2. Standard lab workflow

Use the same workflow for each practical session:

1.  **Understand:** Review the business requirement and identify the
    actors, trust boundaries and protocol.
2.  **Design:** Draw the request flow and list the required endpoints,
    attributes, certificates and credentials.
3.  **Configure:** Implement the configuration in the lab environment.
4.  **Validate:** Test both the expected success path and at least one
    negative path.
5.  **Troubleshoot:** Inspect browser redirects, product logs, HTTP
    responses and token/assertion contents.
6.  **Document:** Record the configuration, test evidence, dependencies
    and rollback steps.

Never use production credentials or real customer data in training
exercises.

## 3. Daily objectives and acceptance checkpoints

### Day 1 -- Product and PingFederate introduction

**Learner should be able to:** - Distinguish identity, authentication,
authorization, federation and provisioning. - Explain the purpose of
PingFederate, PingDirectory, PingAccess and PingOne. - Identify when
SAML, OAuth 2.0 and OIDC are used.

**Knowledge check:** Given a browser SSO, API access and user
provisioning scenario, select the appropriate protocol and product
responsibilities.

**Evidence to collect:** Product comparison notes and a one-page
high-level IAM diagram.

### Day 2 -- Architecture and deployments

**Learner should be able to:** - Identify administrative and runtime
responsibilities. - Explain the role of DNS, load balancers, TLS,
firewalls and certificates. - Distinguish a single-node lab from a
resilient production topology.

**Validation checkpoint:** The learner can trace a browser request to
the relevant PingFederate endpoint and identify the network
dependencies.

**Evidence to collect:** Logical architecture, deployment diagram,
port/dependency matrix and deployment checklist.

### Day 3 -- PingFederate components

**Learner should be able to:** - Explain the relationship between
connections, adapters, contracts, data stores and token services. -
Identify where authentication, attribute retrieval and token issuance
are configured. - Locate relevant logs and configuration areas.

**Troubleshooting drill:** Given a failed connection, identify whether
the issue belongs to the connection, adapter, data store, certificate or
token configuration.

**Evidence to collect:** Component map with a short explanation of each
component.

### Day 4 -- Basic SAML and OAuth onboarding

**Learner should be able to:** - Collect application onboarding
information. - Explain the basic SAML browser SSO flow. - Explain the
OAuth client, authorization server and resource server roles.

**Validation checkpoint:** The learner can identify the Entity ID, ACS
URL, redirect URI, client ID and required scopes in a sample onboarding
request.

**Evidence to collect:** Application onboarding worksheet and basic test
results.

### Day 5 -- Data stores and policy contracts

**Learner should be able to:** - Configure and test a directory data
store. - Explain bind DN, base DN, search filter and search scope. -
Explain how adapter attributes are mapped into a policy contract.

**Troubleshooting drill:** Diagnose an LDAP bind failure, an incorrect
search base and a missing contract attribute.

**Evidence to collect:** Sanitized data-store configuration, LDAP test
output and contract mapping table.

### Day 6 -- Authentication policy design

**Learner should be able to:** - Translate business rules into policy
branches. - Explain policy selectors, success/failure paths and contract
fulfilment. - Design a step-up authentication path without confusing
authentication with application authorization.

**Validation checkpoint:** Test at least one successful path, one
denied/failed path and one conditional branch.

**Evidence to collect:** Policy tree diagram, decision table and test
cases.

### Day 7 -- SAML deep dive

**Learner should be able to:** - Explain the AuthnRequest and SAML
Response exchange. - Validate issuer, audience, recipient, destination,
ACS URL and time conditions. - Explain signing versus encryption and the
role of certificates.

**Troubleshooting drill:** Diagnose an invalid signature, audience
mismatch, expired assertion and incorrect ACS URL.

**Evidence to collect:** Redacted SAML trace, connection settings
checklist and troubleshooting notes. Never include private keys or
sensitive assertion data.

### Day 8 -- OAuth 2.0 and OIDC deep dive

**Learner should be able to:** - Select an appropriate grant for a
browser-based or machine-to-machine client. - Explain the difference
between access tokens and ID tokens. - Validate issuer, audience,
signature, expiry and scopes.

**Validation checkpoint:** Demonstrate Authorization Code with PKCE and
Client Credentials where supported by the configured PingFederate
release.

**Troubleshooting drill:** Diagnose invalid redirect URI, invalid client
authentication, unsupported grant, invalid scope and token validation
errors.

**Evidence to collect:** Redacted token claims, discovery/JWKS test
results and OAuth flow sequence diagram. Do not publish live tokens.

### Day 9 -- External identity provider integration

**Learner should be able to:** - Explain federation trust and the
difference between an upstream IdP and a downstream application. -
Configure a SAML or OIDC connection to the selected external provider. -
Map the external subject and claims to the local identity contract.

**Validation checkpoint:** Complete an external login and verify the
resulting identity and mapped attributes.

**Troubleshooting drill:** Diagnose metadata, issuer, redirect URI,
certificate and claim-mapping mismatches.

**Evidence to collect:** Trust configuration diagram, attribute mapping
table and redacted login trace.

### Day 10 -- Customer authentication

**Learner should be able to:** - Distinguish workforce IAM from CIAM. -
Model customer registration, login, recovery and account lifecycle
journeys. - Identify risks involving account linking, duplicate
identities and account recovery.

**Validation checkpoint:** Demonstrate a customer login journey and a
defined recovery or step-up path.

**Evidence to collect:** Customer journey diagram, policy requirements
and test scenarios.

### Day 11 -- MFA integration

**Learner should be able to:** - Explain factor enrollment, challenge,
verification and recovery. - Distinguish PingID from PingOne MFA and
identify the role of the PingOne platform. - Select an integration
pattern supported by the available tenant and product release.

**Validation checkpoint:** Complete an MFA challenge and demonstrate the
configured failure or recovery behaviour.

**Evidence to collect:** MFA sequence diagram, prerequisites checklist
and test results. Use test accounts and approved test factors only.

### Day 12 -- SCIM and JIT provisioning

**Learner should be able to:** - Explain SCIM resources, schemas and
lifecycle operations. - Distinguish provisioning initiated by a
provisioning client from JIT creation triggered during authentication. -
Explain how matching rules and immutable identifiers reduce duplicate
accounts.

**Validation checkpoint:** Demonstrate a user create/update/deactivate
lifecycle using the selected SCIM target, and demonstrate or explain a
JIT flow.

**Troubleshooting drill:** Diagnose authentication failure to the SCIM
endpoint, schema mismatch, duplicate user and incorrect matching
attribute.

**Evidence to collect:** SCIM request/response examples with credentials
and personal data removed, plus a lifecycle sequence diagram.

### Day 13 -- Configuration management and upgrades

**Learner should be able to:** - Explain configuration export/import and
environment promotion. - Identify environment-specific values and
certificate dependencies. - Prepare a version-specific upgrade and
rollback plan.

**Validation checkpoint:** Produce a backup, configuration promotion
plan and post-upgrade smoke-test checklist.

**Evidence to collect:** Change record, dependency matrix, backup
verification and rollback plan.

**Important:** Do not perform an actual upgrade in a shared training
environment unless the exact supported upgrade path, compatibility
requirements and recovery plan have been confirmed.

### Day 14 -- PingAccess integration

**Learner should be able to:** - Explain the separate roles of
PingFederate and PingAccess. - Configure the required OIDC trust and
client settings. - Trace authentication, token validation and access
enforcement.

**Validation checkpoint:** Access a protected application through
PingAccess after successful PingFederate authentication.

**Troubleshooting drill:** Diagnose a client mismatch, callback
mismatch, invalid token and incorrect identity mapping.

**Evidence to collect:** End-to-end sequence diagram and protected
application test results.

### Day 15 -- PingOne services

**Learner should be able to:** - Explain PingOne organization and
environment concepts. - Identify the services available in the training
tenant. - Distinguish platform administration from individual service
configuration.

**Validation checkpoint:** Locate application, user, policy and service
administration areas available to the learner.

**Evidence to collect:** Tenant/service inventory and a PingOne
capability map.

### Day 16 -- SSO using PingOne

**Learner should be able to:** - Select SAML or OIDC for a sample
application. - Configure the application trust settings and required
claims. - Test login, logout and access assignment.

**Validation checkpoint:** Complete an SSO flow for at least one
application and document the protocol messages or token claims.

**Evidence to collect:** Application onboarding worksheet, flow diagram
and test report.

### Day 17 -- DaVinci, RiskProtect and Authorize

**Learner should be able to:** - Explain orchestration, risk evaluation
and authorization as distinct capabilities. - Identify where a DaVinci
flow can call a connector or decision step. - Explain how risk signals
can influence an authentication journey. - Explain the inputs and
outputs of an authorization decision.

**Validation checkpoint:** Walk through a sample orchestration and
identify where risk and authorization decisions belong.

**Evidence to collect:** Flow diagram, decision table and service
responsibility matrix.

### Day 18 -- LDAP fundamentals

**Learner should be able to:** - Read and construct DNs and LDAP
filters. - Explain DIT, entries, attributes and object classes. -
Perform common LDAP operations securely.

**Validation checkpoint:** Search for a user and group using an LDAP
client and explain the result.

**Evidence to collect:** DIT diagram, LDAP command examples and filter
worksheet.

### Day 19 -- PingDirectory deployment

**Learner should be able to:** - Explain deployment prerequisites and
instance configuration. - Configure a base DN and administrative
access. - Verify service health and secure LDAP connectivity.

**Validation checkpoint:** The directory starts successfully and
responds to an authenticated LDAP search.

**Evidence to collect:** Deployment checklist, sanitized configuration
summary and health-check output.

### Day 20 -- PingData product family

**Learner should be able to:** - Distinguish directory administration,
proxying, synchronization and gateway use cases. - Explain the
source/target relationship in a synchronization design. - Identify the
role of PingDataConsole in supported environments.

**Validation checkpoint:** Select the appropriate PingData component for
three sample requirements and justify the choice.

**Evidence to collect:** Product responsibility matrix and reference
architecture sketches.

### Day 21 -- Applications and virtual hosts

**Learner should be able to:** - Explain the relationship between a
PingAccess application, site, virtual host and protected resource. -
Identify backend destination, hostname, port, TLS and path-matching
requirements. - Trace a reverse-proxy request to the backend.

**Validation checkpoint:** Produce a complete application onboarding
worksheet for a sample web application.

**Evidence to collect:** Application/site/virtual-host mapping and
request-flow diagram.

**Sequencing note:** This is a PingAccess topic in the original 30-day
plan. Treat it as an early application-onboarding preview; revisit and
implement it after the PingAccess architecture session on Day 25.

### Day 22 -- User and group management

**Learner should be able to:** - Create and modify users and groups. -
Explain group membership models and search filters. - Apply
least-privilege directory access controls.

**Validation checkpoint:** Create test users, assign group membership
and verify access using an authorized and unauthorized account.

**Evidence to collect:** Sample LDIF, group membership results and ACI
test notes.

### Day 23 -- Directory replication

**Learner should be able to:** - Explain replication topology and
replication domains. - Validate changes across directory instances. -
Identify common network, topology and initialization problems.

**Validation checkpoint:** Make a change on one instance and verify it
on the peer.

**Evidence to collect:** Replication topology diagram, status output and
troubleshooting record.

### Day 24 -- Backup and recovery

**Learner should be able to:** - Distinguish directory data backups from
configuration backups. - Perform a supported backup and isolated restore
exercise. - Validate restored data and service health.

**Validation checkpoint:** Restore a test backup in an isolated lab and
verify selected entries.

**Evidence to collect:** Backup log, restore checklist and recovery
validation report.

### Day 25 -- PingAccess architecture and features

**Learner should be able to:** - Explain administrative and runtime
responsibilities. - Describe reverse-proxy request processing. - Explain
how authentication context is used by access policies.

**Validation checkpoint:** Trace a request from browser to PingAccess
and backend application, including the authentication dependency.

**Evidence to collect:** PingAccess architecture diagram and component
glossary.

### Day 26 -- Web application onboarding

**Learner should be able to:** - Configure the destination, site,
virtual host and protected resources. - Identify the DNS and TLS
requirements. - Validate backend connectivity through PingAccess.

**Validation checkpoint:** Access the sample application through the
configured PingAccess endpoint.

**Evidence to collect:** Onboarding configuration sheet and
successful/failed request evidence.

### Day 27 -- PingFederate integration

**Learner should be able to:** - Configure and explain the required
trust between PingFederate and PingAccess. - Validate OIDC client,
redirect, issuer and key configuration. - Explain how identity
information is made available to access policies.

**Validation checkpoint:** Complete authentication through PingFederate
and verify the resulting PingAccess session and identity context.

**Evidence to collect:** Integration sequence diagram and redacted
configuration summary.

### Day 28 -- Application authorization

**Learner should be able to:** - Distinguish authentication from
authorization. - Configure resource-level access rules. - Use identity
attributes or group information as policy inputs.

**Validation checkpoint:** Demonstrate allow and deny outcomes for at
least two user roles and two protected resources.

**Evidence to collect:** Policy matrix, test-user matrix and access
decision logs.

### Day 29 -- API protection

**Learner should be able to:** - Explain bearer-token handling and JWT
validation. - Identify issuer, audience, expiry, signature and scope
checks. - Apply resource-specific access requirements.

**Validation checkpoint:** Demonstrate successful access with an
appropriate token and rejection of an invalid, expired or insufficiently
scoped token.

**Evidence to collect:** API test collection, redacted token claims and
access-policy results.

### Day 30 -- Final assessment and demonstration

**Learner should be able to:** - Present the architecture and explain
each product's responsibility. - Demonstrate the authentication and
authorization journey. - Troubleshoot a deliberately introduced
integration failure. - Explain security controls and operational
dependencies.

**Final demonstration checklist:** - \[ \] User identity exists in the
selected identity source. - \[ \] PingFederate authenticates the user or
federates to the selected external IdP. - \[ \] MFA is invoked when
required and available. - \[ \] SAML or OIDC application integration
works. - \[ \] Token claims and validation settings are explained. - \[
\] PingAccess protects the application. - \[ \] Role/resource
authorization produces the expected allow/deny result. - \[ \] API
protection is demonstrated where included in the lab. - \[ \] Logs and
troubleshooting evidence are presented. - \[ \] Configuration and
security documentation are submitted.

## 4. Standard troubleshooting method

Teach learners to troubleshoot from the outside inward:

  -----------------------------------------------------------------------
  Layer                   What to inspect         Common symptoms
  ----------------------- ----------------------- -----------------------
  Browser/application     Redirect URI, cookies,  Redirect loop, callback
                          browser trace,          error, session issue
                          application logs        

  DNS/network             DNS resolution, ports,  Timeout, connection
                          routes, firewall and    refused, wrong
                          load balancer           destination

  TLS/trust               Certificate chain,      TLS handshake or trust
                          hostname, expiry,       failure
                          truststore              

  Federation protocol     SAML metadata, issuer,  Invalid assertion,
                          audience, ACS, OIDC     invalid issuer,
                          issuer and redirect     callback mismatch

  Authentication          Adapter, policy tree,   Login failure,
                          external IdP and MFA    unexpected policy
                          result                  branch

  Directory               Bind DN, base DN,       User not found, bind
                          filter, schema, ACI and failure, access denied
                          replication             

  Token                   Signature, issuer,      Invalid or expired
                          audience, expiry, scope token, insufficient
                          and claims              scope

  Access enforcement      PingAccess application, Unexpected allow or
                          resource and policy     deny
                          mapping                 

  Provisioning            SCIM endpoint,          Failed create/update,
                          authentication, schema  duplicate identity
                          and matching rules      
  -----------------------------------------------------------------------

A good troubleshooting record should include the timestamp, environment,
affected component, correlation/request ID where available, observed
error, relevant redacted log excerpt, root cause, resolution and
prevention.

## 5. Security and operational guardrails

-   Use separate development, test and production environments.
-   Never commit passwords, API secrets, private keys, access tokens or
    refresh tokens to source control.
-   Use least-privilege administrative and service accounts.
-   Protect administrative interfaces and directory ports with network
    controls.
-   Use TLS and validate certificate chains and hostnames.
-   Keep signing and encryption keys protected and plan certificate
    rotation.
-   Validate token issuer, audience, signature, expiry and required
    scopes/claims.
-   Do not log credentials, full tokens or sensitive personal
    information.
-   Use synthetic identities and test data.
-   Record product versions, plugin versions and compatibility
    assumptions.
-   Confirm supported features and deployment patterns against the
    documentation for the exact release and subscription.

## 6. Suggested learner evaluation rubric

  -----------------------------------------------------------------------
  Skill area                          What the instructor evaluates
  ----------------------------------- -----------------------------------
  Conceptual understanding            Correct explanation of IAM roles,
                                      protocols and product boundaries

  Configuration accuracy              Correct settings, endpoints,
                                      mappings, certificates and policies

  Protocol analysis                   Ability to inspect SAML messages,
                                      OAuth redirects and JWT claims

  Troubleshooting                     Ability to isolate a fault using
                                      logs and protocol evidence

  Security                            Least privilege, safe secret
                                      handling and correct token
                                      validation

  Documentation                       Clear architecture, configuration
                                      notes and reproducible test cases

  Demonstration                       Ability to complete and explain an
                                      end-to-end use case
  -----------------------------------------------------------------------

Suggested grading scale: - **90--100%:** Strong implementation and
independent troubleshooting. - **80--89%:** Correct implementation with
limited guidance. - **70--79%:** Core concepts and labs completed; some
troubleshooting support needed. - **Below 70%:** Revisit foundational
concepts and repeat the relevant labs.

## 7. Instructor preparation checklist

Before each cohort: - \[ \] Confirm Ping product versions and
compatibility. - \[ \] Confirm access to product installers, images or
approved lab environments. - \[ \] Confirm PingOne tenant services and
entitlements. - \[ \] Prepare synthetic users, groups, applications and
test certificates. - \[ \] Verify DNS, ports, TLS and network access. -
\[ \] Prepare a working baseline configuration and a reset procedure. -
\[ \] Prepare one intentional failure per major lab. - \[ \] Prepare
redacted sample logs, SAML traces and JWTs. - \[ \] Confirm that
learners have individual lab credentials. - \[ \] Prepare a final
project acceptance checklist.

## 8. Official documentation and release references

Use the documentation matching the exact product release and licensed
services in the lab:

-   [Ping Identity Documentation](https://docs.pingidentity.com/)
-   [Ping Identity Support](https://support.pingidentity.com/)
-   [Ping Identity Developer
    Resources](https://developer.pingidentity.com/)

Do not assume that a feature, connector, adapter, deployment method or
integration is available in every release or subscription. Confirm
support before building a course exercise around it.

------------------------------------------------------------------------

**Course completion standard:** A learner completes the program when
they can explain the architecture, perform the assigned practical tasks,
validate both successful and unsuccessful access paths, troubleshoot a
representative failure, and present the final integrated IAM project.
