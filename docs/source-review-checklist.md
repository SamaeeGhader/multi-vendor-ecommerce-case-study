# Source review checklist

Use this checklist after the project source is supplied. Do not mark an item as implemented until the code or project documentation confirms it.

## Project identity and contribution
- [ ] Confirm which project details may be disclosed in the public case study.
- [ ] Confirm the project period and the developer's personal responsibilities.
- [ ] Identify which modules were personally designed, implemented, maintained, or only supported.
- [ ] Confirm whether the public website and admin panel are part of the same codebase.

## Stack and structure
- [ ] Confirm Laravel and Vue.js versions.
- [ ] Identify PHP version, package manager, frontend build tool, and other dependencies.
- [ ] Map backend, frontend, shared components, and deployment structure.
- [ ] Identify API style, route organization, validation, and error-handling conventions.

## Data and multi-vendor boundaries
- [ ] Review schema, migrations, model relationships, indexes, and data constraints.
- [ ] Verify how vendor/store ownership is represented.
- [ ] Check authorization and data isolation between vendors.
- [ ] Review product variants, attributes, stock, and warehouse consistency.

## Commerce workflows
- [ ] Trace product creation and price updates.
- [ ] Trace cart, order, invoice, payment, cancellation, and refund flows if present.
- [ ] Review discount and coupon eligibility rules.
- [ ] Review shipping methods, delivery slots, and capacity rules.
- [ ] Verify settlement/clearing screens and their actual business meaning.

## Integrations and operations
- [ ] Identify payment gateway, SMS, notification, shipping, and other integrations.
- [ ] Check queues, scheduled jobs, cache, file storage, and external services if present.
- [ ] Review logging, backup/restore, monitoring, and deployment procedures.

## Quality and security
- [ ] Identify automated tests and their scope.
- [ ] Review authentication, authorization, input validation, and file-upload controls.
- [ ] Check secrets handling and environment configuration.
- [ ] Review dependency health and known security-sensitive code paths.

## Portfolio publication
- [ ] Remove credentials, tokens, customer data, and production identifiers.
- [ ] Confirm permission to publish every screenshot and technical detail.
- [ ] Replace illustrative descriptions with verified implementation details.
- [ ] Keep private source code and proprietary assets out of the public repository.
- [ ] Keep the public case-study repository separate from the private source-code repository.
