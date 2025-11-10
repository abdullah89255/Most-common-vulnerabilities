# Most-common-vulnerabilities


## 🧭 1) **Authentication & Session Bugs**

These are among the *highest-paying* categories because they often lead to **Account Takeover (ATO)**.

### Look for:

* **Broken authentication logic**

  * Missing rate-limits or brute-force protections
  * Password reset token reuse or weak validation
  * Session fixation (same session after login)
  * Login bypass via parameter tampering (e.g., `is_admin=true`)
* **Weak session handling**

  * Session tokens not invalidated on logout
  * JWTs without signature verification or using `none` algorithm
  * Predictable session IDs

### Where to check:

Login endpoints, `/auth/*`, `/api/user/*`, mobile API requests, password reset and 2FA flows.

---

## 💣 2) **Access Control / Authorization Flaws**

Extremely common, often high-impact.

### Look for:

* **IDOR (Insecure Direct Object Reference)**

  * Changing user IDs or resource IDs in URLs or JSON requests:
    `GET /api/v1/user/123 → 124`
  * Test for horizontal (same role) and vertical (privilege escalation) access.
* **Privilege escalation**

  * Non-admin user can call admin endpoints or modify roles.
  * Hidden parameters or unvalidated permissions in APIs.

### Where:

All CRUD APIs, especially `/user/`, `/order/`, `/admin/`, `/account/`.

---

## 🧩 3) **Injection Vulnerabilities**

Classic, still relevant, sometimes chainable to RCE.

### Look for:

* **SQL Injection** (`' or 1=1--`, blind via timing, or error messages)
* **Command Injection** (`; cat /etc/passwd`)
* **NoSQL Injection** (MongoDB `$ne`, `$where`, etc.)
* **Template Injection** (`{{7*7}}`, `${7*7}`)
* **GraphQL injection** (nested queries, aliasing, introspection misuse)

### Tools:

`sqlmap`, `NoSQLMap`, Burp Intruder, manual fuzzing with parameter lists.

---

## 🧠 4) **Cross-Site Scripting (XSS)**

Still one of the most common web bounties — easy to find, but low-to-medium reward unless exploitable for account takeover.

### Look for:

* **Reflected XSS** (user input echoed immediately in HTML)
* **Stored XSS** (user input stored and shown to others — profile, comments)
* **DOM-based XSS** (client-side JS sinks like `innerHTML`, `document.write`)

### Where:

Search boxes, comments, profile fields, feedback forms, query parameters.

### Tools:

Burp, `dalfox`, `kxss`, `XSStrike`, or manual payload testing.

---

## 🌐 5) **Cross-Site Request Forgery (CSRF)**

Often overlooked but still valuable if it performs a **state-changing action** (like changing password, deleting account).

### Look for:

* Sensitive actions (POST/PUT/DELETE) that lack CSRF tokens.
* APIs accepting `application/x-www-form-urlencoded` requests from browsers.
* SameSite cookie misconfiguration (`SameSite=None` + no CSRF token).

---

## 📦 6) **Server-Side Request Forgery (SSRF)**

Common in image fetchers, PDF generators, webhook testers.

### Look for:

* Parameters like `url=`, `fetch=`, `path=`, `feed=`.
* Ability to fetch internal or cloud metadata endpoints (`169.254.169.254`).
* File scheme or localhost SSRF (`file://`, `http://127.0.0.1`).

### Tools:

Burp Collaborator, `interactsh`, custom payload lists, Burp Repeater tests.

---

## 🧱 7) **File Upload & Path Traversal**

Often leads to RCE, defacement, or data leak.

### Look for:

* Uploads without file type/content validation.
* Uploading `.php`, `.jsp`, `.aspx`, `.svg` with embedded code.
* Traversal: `../../../../etc/passwd` or `../` in file paths.
* Upload paths accessible directly (`/uploads/filename`).

---

## 🧩 8) **Information Disclosure / Misconfigurations**

Low-impact individually, but can lead to bigger chains.

### Look for:

* `.git/`, `.env`, backup files (`.bak`, `.old`, `config.php~`)
* Verbose error messages with stack traces
* Directory listing enabled (`/uploads/`, `/logs/`)
* Leaked API keys, tokens, or credentials in JS files or responses.
* Misconfigured CORS (`Access-Control-Allow-Origin: *`) exposing APIs.

### Tools:

`dirsearch`, `gobuster`, `waybackurls`, `secretfinder`, `trufflehog`.

---

## 🔗 9) **Open Redirect**

Good for chaining (phishing → session theft).

### Look for:

* `redirect=`, `url=`, `next=` parameters that accept external URLs.
* Bypass tricks: double encoding, protocol-relative URLs (`//evil.com`).

---

## 🧰 10) **Business Logic Flaws**

These pay *very* well because they’re unique.

### Look for:

* Bypassing payment or subscription logic.
* Redeeming coupons multiple times.
* Modifying prices or quantities via hidden fields.
* Abusing invite or reward systems.

### How to find:

Manual testing + understanding workflow. Automation rarely helps here.

---

## ☁️ 11) **Cloud / Infrastructure Issues**

More advanced, but huge payouts when valid.

### Look for:

* Public S3/GCS buckets exposing data.
* Exposed cloud metadata or IAM credentials (via SSRF or misconfig).
* Misconfigured DNS (subdomain takeover).
* CI/CD tokens in build logs or .env files.

---

## 🧍‍♀️ 12) **Client-Side / Mobile Issues**

* Insecure local storage of tokens or passwords.
* Hardcoded API keys in mobile apps.
* Missing certificate pinning → MITM.

---

## 🔒 13) **Vulnerable Dependencies**

If version numbers are exposed or `package.json`, `composer.lock`, or `Gemfile.lock` files are public, check CVEs.

### Tools:

`npm audit`, `retire.js`, `wpscan`, `nmap --script vuln`, `dependency-check`.

---

## 🔁 14) **Race Conditions**

Tricky but often valuable.

### Look for:

* API actions (like transferring funds, redeeming vouchers) that can be triggered simultaneously.
* Lack of atomic checks.

### Tools:

`Turbo Intruder` (Burp extension), `racepwn`.

---

## 🏁 15) **Third-Party Integrations**

* OAuth misconfigurations (open redirects, weak `state` parameter).
* Webhook abuse.
* Payment gateway trust issues.

---

### 🧠 Pro Tip — focus on *impact over bug type*:

Triagers and bounty programs reward based on **impact**, not just the vulnerability category.
For example:

* A low-impact XSS → $0–$100
* A stored XSS that steals sessions from admin → $1,000+
* An IDOR that gives full access to another user’s data → $2,000+
* SSRF to internal AWS metadata → $5,000–$15,000+

---

