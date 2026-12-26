# Syllabus

One concept and one committed artifact per session of about 2 hours: a 10 to 15 minute lesson, then building. A week may take more than one session. Numbers starting with S or F are extra groundwork.

## 0. Starter

- [ ] **S1. Terminal and Git:** files, commands, commits, branches. *Artifact:* a first commit in this repository
- [ ] **S2. Python outside notebooks:** scripts, functions, lists and dictionaries, modules. *Artifact:* a command-line program in several files
- [ ] **S3. Errors and classes:** tracebacks, exceptions, simple classes. *Artifact:* the S2 program handling bad input
- [ ] **S4. A tiny throwaway web app:** request, response, a program that stays running. *Artifact:* a two-page Flask app under `learn/`

## 1. Design

- [ ] **1. Requirements:** asking the client, functional and non-functional needs, cutting scope. *Artifact:* `docs/requirements.md`
- [ ] **2. Screens and roles:** user flows, who can see and do what. *Artifact:* `docs/screens.md`
- [ ] **3. Data model and architecture:** entities, states, rules, trust boundaries, trade-offs. *Artifact:* `docs/data-model.md`, `docs/architecture.md`

## 2. Foundations

- [ ] **4. Reproducible tooling:** environments, lockfiles, project layout. *Artifact:* a project anyone can install
- [ ] **5. Flask internals and first deploy:** WSGI, app factory, contexts, configuration, a basic container. *Artifact:* an empty app running on a server
- [ ] **6. Automated testing:** unit and integration tests, a test database. *Artifact:* tests that run with one command

## 3. Data

- [ ] **7. Relational modeling:** normalisation, keys and constraints. *Artifact:* first tables
- [ ] **8. Transactions:** sessions, isolation, concurrent writes. *Artifact:* a test that reproduces a race, then passes
- [ ] **9. Migrations:** changing a live schema safely. *Artifact:* a reviewed migration
- [ ] **10. Keeping companies apart:** where isolation is enforced. *Artifact:* tests that try to cross companies
- [ ] **11. Indexes:** storage, query plans. *Artifact:* a slow query made fast, with both plans

## 4. Web

- [ ] **12. HTTP and reverse proxies:** the request on the wire, HTTPS, timeouts. *Artifact:* HTTPS on your server
- [ ] **13. Login and sessions:** passwords, cookies, tokens, forgery attacks. *Artifact:* signup and login
- [ ] **14. Roles and visibility:** authorisation on every read and write. *Artifact:* a permission test for each role
- [ ] **F1. HTML, CSS and JavaScript:** the page, forms, events, fetching data. *Artifact:* a small form that calls an API
- [ ] **F2. TypeScript:** types, objects, async code. *Artifact:* F1 converted, with no type errors
- [ ] **F3. React:** components, props, state, lists and forms. *Artifact:* a small list-and-add screen
- [ ] **15. TanStack Start and the BFF:** server rendering, server functions, what the browser may know. *Artifact:* first screens
- [ ] **16. Untrusted input:** validation, injection, rate limits, the OWASP list. *Artifact:* a hardened public form

## 5. Production

- [ ] **17. Background work and email:** retries, doing something once. *Artifact:* a worker that sends reminders
- [ ] **18. History and privacy:** audit trails, soft delete, erasure. *Artifact:* a record that can be erased properly
- [ ] **19. Linux and Docker:** processes, limits, graceful shutdown. *Artifact:* production container setup
- [ ] **20. Backups and recovery:** what to copy, where, and proving it restores. *Artifact:* a rehearsed restore
- [ ] **21. Observability and load:** logs, metrics, latency, load testing. *Artifact:* a load test report
