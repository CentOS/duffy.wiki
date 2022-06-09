# Services

Duffy consists of a bunch of related services. Together, they manage the lifecycle of differently configured nodes, making them available for use in CI tests.

Technically, all these services can run on different hosts. Because the actual Duffy services share common configuration and are relatively lightweight it’s practical to run them on a single node, with the database optionally on an existing server.

## Web API

This service offers a self-documenting CRUD/REST API and is the outward-facing element of a Duffy deployment. Users (*tenants*) can create *sessions* of nodes, specifying how many of what configuration they want to use for a limited time in their tests. The service then attempts to allocate matching nodes out of *pools* of alike nodes, reserves them for a tenant and installs their configured SSH key to enable access. After a tenant is done using these nodes, they retire the session and the service marks the nodes to be deprovisioned and possibly reused.

## Legacy Metaclient

This optional service acts as an intermediary between legacy API clients and the current web API. It accepts requests in the legacy format, transforms them for the new API, forwards them and does the same in reverse for the responses.

## Task Worker

This service performs background tasks: maintain levels of node pools by provisioning new nodes if they’re understrength, deprovision nodes after use, expire sessions past their lifetime.

## Database

Both the web API and task workers access a relational database which stores information about sessions, nodes, tenants and how they are related. Records in this database are kept indefinitely, instead of deletion they are marked as *retired*.

Fpr production use, it’s recommended to use PostgreSQL as the underlying RDBMS.