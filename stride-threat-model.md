# STRIDE Threat Model Register

| ID | STRIDE Category | Target Asset | Abuse Case (Attack Scenario) | Risk Rank | Ranked Mitigation |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **T-01** | **S**poofing | AST-01 (Login) | Attacker uses SQL injection (`' OR 1=1--`) to bypass login and impersonate the Admin. | **Critical (1)** | Use parameterized SQL queries and enforce Multi-Factor Authentication (MFA). |
| **T-02** | **T**ampering | AST-01 (API) | Attacker intercepts a checkout request in Burp Suite and changes the item price to 0. | **High (2)** | Validate all prices and inputs strictly on the server side; never trust client data. |
| **T-03** | **R**epudiation | AST-01 / AST-02 | Attacker modifies or deletes user records without leaving audit logs. | **Medium (3)** | Enable centralized, append-only logging for all authentication and admin actions. |
| **T-04** | **I**nformation Disclosure | AST-02 (DB) | Attacker triggers verbose error messages or SQLi to dump user password hashes. | **Critical (1)** | Disable debug stack traces; hash passwords with Argon2/bcrypt; encrypt sensitive fields. |
| **T-05** | **D**enial of Service | AST-01 (Web) | Attacker floods the search or login endpoint with thousands of requests, crashing the container. | **Medium (4)** | Implement rate limiting, request size caps, and Docker CPU/memory limits. |
| **T-06** | **E**levation of Privilege | AST-01 (Admin) | A normal customer directly accesses `/administration` or tampers with JWT tokens to gain admin rights. | **High (2)** | Enforce strict server-side Role-Based Access Control (RBAC) and verify JWT signatures. |
