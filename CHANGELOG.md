# Changelog

All notable changes are tracked here using the repository commit message format:

```text
MODULE_NAME#123 - short description
```

Entries are grouped by module, then by change type. Within each change type, entries read from oldest to newest.

## Repository

### Added

- GLOBAL_CONFIG#1 - add scoped agent guidance and skill folders
- GLOBAL_CONFIG#2 - add OpenAPI contract workflow
- GLOBAL_CONFIG#3 - add GitHub Actions CI validation
- GLOBAL_CONFIG#4 - add project navigation guides
- GLOBAL_CONFIG#5 - add Minikube local Kubernetes deployment
- GLOBAL_CONFIG#6 - add formatter validation
- BUGFIX#2 - add auth schema and role-aware UI correction spec
- GLOBAL_CONFIG#8 - add CLAUDE.md and module-scoped rules importing AGENTS.md files
- TICKET_PLATFORM#13 - add my orders cross-component specification
- TICKET_PLATFORM#14 - add owned event deletion specification
- TICKET_PLATFORM#15 - add customer order cancellation specification
- TICKET_PLATFORM#16 - add assistant service design plan

### Changed

- GLOBAL_CONFIG#4 - add pull request iteration and style guidance
- GLOBAL_CONFIG#5 - organize changelog entries
- TICKET_CONTRACTS#3 - add split OpenAPI contract bundling workflow
- GLOBAL_CONFIG#7 - require latest main for new branches
- BUGFIX#2 - add explicit primary and analytical datasource configuration

## ticket-order-api

### Added

- GLOBAL_CONFIG#1 - add scoped agent guidance and skill folders
- TICKET_SERVICE#1 - add user persistence and postgres wiring
- TICKET_SERVICE#2 - add OpenAPI MapStruct mapping
- TICKET_SERVICE#4 - add session login authentication and spec
- TICKET_SERVICE#5 - add registration authentication flow
- TICKET_SERVICE#6 - add event management specification
- TICKET_SERVICE#6 - add event management API implementation
- TICKET_SERVICE#7 - add backend observability
- TICKET_SERVICE#8 - add read-replica CQRS datasource split
- TICKET_SERVICE#9 - add API pagination specification
- TICKET_SERVICE#10 - add security hardening across auth, authorization, and actuator access
- TICKET_SERVICE#11 - add event image and video attachment endpoints
- TICKET_PORTAL#12 - add draft event patching and checksum-aware video replacement
- TICKET_PLATFORM#13 - add customer my orders endpoint
- TICKET_PLATFORM#14 - add owned draft event deletion endpoint
- TICKET_PLATFORM#15 - add customer order cancellation endpoint
- TICKET_SERVICE#12 - add admin user management endpoints

### Changed

- TICKET_SERVICE#3 - align user persistence mapping with users relation
- TICKET_SERVICE#4 - replace hello smoke endpoint with actuator health
- TICKET_SERVICE#6 - address event management review comments
- TICKET_SERVICE#7 - address observability review comments
- BUGFIX#2 - keep operational persistence on the primary transactional datasource
- TICKET_PORTAL#3 - add customer-owned event-order backend behavior
- BUGFIX#3 - avoid join-fetching event orders for paged event queries
- BUGFIX#4 - remove unused DomainUserDetailsService from the security adapter
- BUGFIX#5 - enforce hexagonal layer boundaries with ArchUnit and remove framework leaks from the application layer

## ticket-order-api-contract

### Added

- TICKET_CONTRACTS#1 - add ticket service OpenAPI contract
- TICKET_CONTRACTS#4 - add UI-facing event and auth contract fields
- TICKET_CONTRACTS#3 - add event management contract
- TICKET_SERVICE#9 - add pagination contract specification
- TICKET_CONTRACTS#11 - add event image and video attachment contract
- TICKET_PORTAL#12 - add my events management patch contract
- TICKET_PLATFORM#13 - add customer my orders contract
- TICKET_PLATFORM#14 - add owned draft event deletion contract
- TICKET_PLATFORM#15 - add customer order cancellation contract
- TICKET_SERVICE#12 - add admin user management contract

### Changed

- TICKET_CONTRACTS#2 - align contract with login authentication
- TICKET_SERVICE#5 - add registration authentication flow
- TICKET_SERVICE#6 - address event management review comments
- TICKET_PORTAL#3 - add booked-place ownership hints to event contract
- TICKET_PORTAL#12 - require video checksum metadata for upload confirmation

## ticket-order-db-migrations

### Added

- DATABASE_MIGRATIONS#1 - add Java database migration modules
- DATABASE_MIGRATIONS#3 - add event management schema
- DATABASE_MIGRATIONS#11 - add event image and video URL columns

### Changed

- DATABASE_MIGRATIONS#2 - rename application user migrations
- TICKET_SERVICE#6 - address event management review comments
- BUGFIX#2 - move migration schema selection to Maven profiles
- TICKET_PORTAL#3 - add transactional event-order customer ownership

## ticket-order-web

### Added

- GLOBAL_CONFIG#1 - add scoped agent guidance and skill folders
- TICKET_PORTAL#1 - add OpenAPI client generation
- TICKET_PORTAL#2 - add initial TypeScript Tailwind ticketing UI, startup fixes, and review guidance
- TICKET_SERVICE#9 - add UI pagination specification
- TICKET_PORTAL#4 - add public functional access specification
- TICKET_PORTAL#6 - add event creation page for managers and admins
- TICKET_PORTAL#11 - add event image and video attachment UI
- TICKET_PORTAL#12 - add my events page for managers and admins
- TICKET_PLATFORM#13 - add routed customer my orders page
- TICKET_PLATFORM#14 - add owned draft event deletion from my events
- TICKET_PLATFORM#15 - add customer order cancellation from my orders

### Changed

- BUGFIX#1 - fix Docker image builds and Compose startup
- BUGFIX#2 - hide auth actions after login and add role-aware home actions
- TICKET_PORTAL#3 - connect customer event browsing and booking UI to API
- TICKET_SERVICE#9 - support paginated event and order lists
- TICKET_PORTAL#5 - harden web module architecture, tooling, security, and accessibility
