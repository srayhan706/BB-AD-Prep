# 🌍 Web Technology & Internet: Written Question Bank for Bangladesh Bank AD (ICT)

> **Syllabus basis (from `wholesyllabus.png`, Topic 13):** HTML, CSS, JavaScript Basics · Client-Server Architecture · HTTP Methods · HTTP Status Codes · REST API · Cookies vs Sessions · JSON vs XML · Web Server vs Application Server · Authentication Tokens · Web Security Basics
> (Reference texts: MDN Web Docs; Deitel *Internet & World Wide Web: How to Program*; Jon Duckett *HTML & CSS* and *JavaScript & jQuery*; RFC 9110 (HTTP Semantics); OWASP)
>
> **How to use:** Written-exam bank: Part B has full model answers, Part C is the night-before cheat sheet. This topic's MCQs (old Part A) now live in `Preliminary/ICT/06 - Client-Server, Web Programming and Internet/Web_MCQ.md`.
>
> ⭐ = very frequently asked  |  🧮 = output prediction / trace problem (written exam favourite)
>
> 🔗 DNS, TCP and the "what happens when you type a URL" flow are in `04 - Computer Networking` (Q24, Q26); SQLi/XSS/CSRF in depth are in `08 - Cyber Security and Cryptography` (Q8).

---

## 📑 Table of Contents

- [Part B: Written & Problem-Solving Questions](#part-b-written--problem-solving-questions)
- [Part C: Last-Minute Cheat Sheet](#part-c-last-minute-cheat-sheet)

---

# Part B: Written & Problem-Solving Questions

> 💡 **Written exam tip:** For "differentiate" questions, use a **table with at least 5 points**. For HTML/CSS/JS questions, write short but complete code, and show the **request and response** format for HTTP questions.

---

### Q1. ⭐⭐⭐ Explain the client-server architecture of the web (2-tier vs 3-tier).

```
 ┌──────────┐  HTTP request   ┌──────────────┐   SQL    ┌──────────────┐
 │  Client  │ ───────────────►│  Web / App   │ ───────► │   Database   │
 │ (Browser,│                 │   Server     │          │   Server     │
 │  mobile) │ ◄─────────────── │ (logic)      │ ◄─────── │ (Oracle,     │
 └──────────┘  HTTP response  └──────────────┘  rows    │  PostgreSQL) │
  Presentation tier            Application tier          Data tier
```

| Point | 2-tier | 3-tier |
|---|---|---|
| Structure | Client ↔ Database | Client ↔ App server ↔ Database |
| Business logic | In client (fat client) or DB | In the middle tier |
| Security | DB exposed to clients | DB hidden behind app tier |
| Scalability | Limited | High (scale each tier independently) |
| Maintenance | Update every client | Update the server only |
| Example | Desktop app querying DB directly | Internet banking |

**Request flow:** URL → DNS lookup → TCP (+TLS) handshake → HTTP request → server processes (may query DB) → HTTP response (HTML/JSON) → browser parses HTML, builds the DOM, applies CSS, runs JS, renders.

---

### Q2. ⭐⭐⭐ Explain HTTP request/response structure and HTTP methods.

**Request:**
```http
POST /api/v1/transfers HTTP/1.1
Host: ibank.example.com
Content-Type: application/json
Authorization: Bearer eyJhbGciOi...
Content-Length: 58

{"from": "1001", "to": "2002", "amount": 5000.00}
```

**Response:**
```http
HTTP/1.1 201 Created
Content-Type: application/json
Location: /api/v1/transfers/98765
Set-Cookie: sid=abc123; HttpOnly; Secure; SameSite=Strict

{"id": 98765, "status": "PENDING"}
```

| Method | Purpose | Request body | Safe | Idempotent | Typical success code |
|---|---|---|---|---|---|
| GET | Retrieve a resource | No | ✔ | ✔ | 200 |
| POST | Create / submit data | Yes | ✘ | ✘ | 201 / 200 |
| PUT | Replace a resource | Yes | ✘ | ✔ | 200 / 204 |
| PATCH | Partially update | Yes | ✘ | ✘ (not guaranteed) | 200 / 204 |
| DELETE | Remove | Optional | ✘ | ✔ | 204 / 200 |
| HEAD | Headers only | No | ✔ | ✔ | 200 |
| OPTIONS | Allowed methods / CORS preflight | No | ✔ | ✔ | 204 |

**GET vs POST:**

| GET | POST |
|---|---|
| Data in URL query string | Data in body |
| Visible, logged, bookmarkable | Not shown in URL |
| Length limited by URL | No practical limit |
| Cached | Not cached by default |
| Safe and idempotent | Neither |
| For retrieval/search | For login, payments, uploads |

---

### Q3. ⭐⭐⭐ Explain HTTP status codes with examples.

| Class | Code | Meaning | When |
|---|---|---|---|
| 1xx Informational | 100 Continue | Send the body | Large uploads |
| | 101 Switching Protocols | Upgrade | WebSocket |
| 2xx Success | **200 OK** | Request succeeded | Normal GET |
| | **201 Created** | Resource created | POST new account |
| | 202 Accepted | Queued for processing | Batch job |
| | **204 No Content** | Success, no body | DELETE |
| 3xx Redirection | **301 Moved Permanently** | New permanent URL | http → https migration |
| | **302 Found** | Temporary redirect | After login |
| | **304 Not Modified** | Use cached copy | Conditional GET (ETag) |
| 4xx Client error | **400 Bad Request** | Malformed / invalid input | Bad JSON |
| | **401 Unauthorized** | Not authenticated | Missing/expired token |
| | **403 Forbidden** | Authenticated but no permission | Teller accessing admin page |
| | **404 Not Found** | Resource doesn't exist | Wrong URL |
| | 405 Method Not Allowed | Wrong method | DELETE on read-only |
| | 409 Conflict | State conflict | Duplicate transaction ID |
| | 429 Too Many Requests | Rate limit exceeded | API throttling |
| 5xx Server error | **500 Internal Server Error** | Unhandled exception | Bug |
| | **502 Bad Gateway** | Invalid upstream response | Reverse proxy → crashed app |
| | **503 Service Unavailable** | Overloaded / maintenance | Planned downtime |
| | **504 Gateway Timeout** | Upstream too slow | DB query timed out |

---

### Q4. ⭐⭐⭐ What is a REST API? Design REST endpoints for a banking system.

**REST constraints:**
1. **Client-server** separation.
2. **Stateless:** each request carries everything needed (e.g. token); no server session state.
3. **Cacheable:** responses label themselves cacheable or not.
4. **Uniform interface:** resources identified by URIs, manipulated through representations (JSON), self-descriptive messages, HATEOAS.
5. **Layered system:** proxies, load balancers, gateways transparent to the client.
6. **Code on demand** (optional).

**Endpoint design:**

| Action | Method & URI | Success |
|---|---|---|
| List customers | `GET /api/v1/customers?page=1&size=20` | 200 |
| Get one customer | `GET /api/v1/customers/{id}` | 200 / 404 |
| Create customer | `POST /api/v1/customers` | 201 |
| Update customer | `PUT /api/v1/customers/{id}` | 200 |
| Change phone only | `PATCH /api/v1/customers/{id}` | 200 |
| Close account | `DELETE /api/v1/accounts/{accNo}` | 204 |
| Accounts of a customer | `GET /api/v1/customers/{id}/accounts` | 200 |
| Make transfer | `POST /api/v1/transfers` (with `Idempotency-Key` header) | 201 |

**Best practices:** nouns not verbs, plural resources, versioning (`/v1`), proper status codes, pagination & filtering, HTTPS only, authentication (OAuth 2.0 / JWT), rate limiting, input validation, consistent error format (`{"error": "INSUFFICIENT_FUNDS", "message": "…"}`), documentation (OpenAPI/Swagger).

| REST | SOAP |
|---|---|
| Architectural style | Protocol |
| JSON, XML, others | XML only (SOAP envelope) |
| Uses HTTP methods | Usually POST only |
| Lightweight, cacheable | Heavier, not cacheable |
| Contract optional (OpenAPI) | Strict contract (WSDL) |
| Security via HTTPS, OAuth | WS-Security built in |

---

### Q5. ⭐⭐⭐ Differentiate cookies and sessions. How is state maintained over stateless HTTP?

| Point | Cookie | Session |
|---|---|---|
| Stored at | Client (browser) | Server (memory, DB, Redis) |
| Size | ~4 KB per cookie | Limited only by server |
| Security | Can be viewed/modified by user; must not hold sensitive data | Data hidden from client |
| Lifetime | Until expiry (persistent) or browser close (session cookie) | Until timeout or logout |
| Sent | Automatically with every request to the domain | Only the session ID (via cookie/URL) |
| Server load | None | Uses server resources |
| Use | Preferences, remember-me, tracking | Login state, shopping cart, user identity |

**How sessions work:**
1. User logs in; server creates a session record `{sid: "abc123", user: 1001}`.
2. Server responds with `Set-Cookie: sid=abc123; HttpOnly; Secure; SameSite=Strict`.
3. Browser sends `Cookie: sid=abc123` on every request; server looks up the session.
4. Logout/timeout destroys the session.

**Other state mechanisms:** URL rewriting, hidden form fields, Web Storage (localStorage/sessionStorage), **tokens** (JWT).

**Session security:** regenerate session ID after login (prevent session fixation), short idle timeout (banks: 5–10 min), HttpOnly + Secure + SameSite, invalidate on logout.

---

### Q6. ⭐⭐ Differentiate JSON and XML with an example.

```json
{
  "account": {
    "number": "1001",
    "type": "SAVINGS",
    "balance": 25000.50,
    "holders": ["Rahim", "Karim"]
  }
}
```
```xml
<?xml version="1.0" encoding="UTF-8"?>
<account type="SAVINGS">
  <number>1001</number>
  <balance currency="BDT">25000.50</balance>
  <holders>
    <holder>Rahim</holder>
    <holder>Karim</holder>
  </holders>
</account>
```

| Point | JSON | XML |
|---|---|---|
| Full form | JavaScript Object Notation | eXtensible Markup Language |
| Syntax | Key-value pairs, arrays | Tags (opening/closing), attributes |
| Size | Compact | Verbose |
| Data types | String, number, boolean, null, object, array | Everything is text (types via XSD) |
| Arrays | Native | No native arrays (repeated elements) |
| Comments | Not allowed | Allowed |
| Validation | JSON Schema | DTD, XSD |
| Querying | JSONPath | XPath, XQuery, XSLT |
| Parsing in JS | `JSON.parse()` (fast) | DOM/SAX parser |
| Namespaces | No | Yes |
| Use | REST APIs, web/mobile apps, config | SOAP, documents, ISO 20022 financial messages, RSS, SVG |

---

### Q7. ⭐⭐⭐ Differentiate web server and application server.

| Point | Web server | Application server |
|---|---|---|
| Main job | Serve static content (HTML, CSS, JS, images) over HTTP | Execute business logic and generate dynamic content |
| Protocols | HTTP/HTTPS | HTTP + RMI, RPC, JMS, etc. |
| Features | Caching, compression, TLS termination, reverse proxy, load balancing | Transactions, connection pooling, messaging, security, clustering, EJB/servlet containers |
| Dynamic content | Via plug-ins/modules (CGI, PHP-FPM) or by proxying to an app server | Native |
| Resource usage | Lightweight | Heavier |
| Examples | Apache HTTP Server, Nginx, Microsoft IIS, LiteSpeed | Apache Tomcat, JBoss/WildFly, Oracle WebLogic, IBM WebSphere, GlassFish, Node.js/Express, Gunicorn |

**Typical deployment:**
```
Browser ─HTTPS─► Nginx (TLS, static files, load balancing) ─► Tomcat/Node app servers ─► Database
```

---

### Q8. ⭐⭐⭐ Explain token-based authentication (JWT). Compare it with session-based authentication.

**JWT structure:** `xxxxx.yyyyy.zzzzz`
```
Header:    {"alg": "HS256", "typ": "JWT"}
Payload:   {"sub": "1001", "role": "customer", "iat": 1761100000, "exp": 1761100900}
Signature: HMACSHA256(base64url(header) + "." + base64url(payload), secret)
```

**Flow:**
```
1. Client ── POST /login {user, password, OTP} ──────────► Auth server
2. Client ◄── 200 {access_token (15 min), refresh_token} ── Auth server
3. Client ── GET /accounts  Authorization: Bearer <access_token> ─► API
4. API verifies signature & expiry (no DB lookup) → 200 data
5. When expired: POST /token/refresh with refresh_token → new access token
```

| Point | Session-based | Token-based (JWT) |
|---|---|---|
| State | Stateful (server stores session) | Stateless (token is self-contained) |
| Storage | Session ID in cookie; data on server | Token on client (memory / HttpOnly cookie) |
| Scalability | Needs shared session store across servers | Easy horizontal scaling |
| Revocation | Easy (delete session) | Hard before expiry (short expiry, deny-list, refresh rotation) |
| Cross-domain / mobile / APIs | Harder | Well suited |
| Size | Small cookie | Larger header |
| CSRF risk | Yes (cookies auto-sent) | Lower if sent in Authorization header |
| XSS risk | Lower with HttpOnly | Higher if stored in localStorage |

**OAuth 2.0 roles:** resource owner (user), client (app), authorization server, resource server. **OpenID Connect** adds identity (ID token). **API keys** identify applications, not users.

---

### Q9. ⭐⭐ Write an HTML form with CSS and JavaScript validation (login page).

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Bank Login</title>
  <style>
    body   { font-family: Arial, sans-serif; background: #f4f6f9; }
    .box   { width: 320px; margin: 80px auto; padding: 24px; background: #fff;
             border-radius: 8px; box-shadow: 0 2px 8px rgba(0,0,0,.15); }
    input  { width: 100%; padding: 8px; margin: 8px 0; box-sizing: border-box; }
    button { width: 100%; padding: 10px; background: #00563f; color: #fff; border: none; }
    .error { color: #c00; font-size: 0.9em; }
  </style>
</head>
<body>
  <form class="box" id="loginForm" action="/login" method="POST">
    <h2>Internet Banking</h2>
    <label for="uid">User ID</label>
    <input type="text" id="uid" name="uid" required>
    <label for="pwd">Password</label>
    <input type="password" id="pwd" name="pwd" required minlength="8">
    <p class="error" id="msg"></p>
    <button type="submit">Login</button>
  </form>

  <script>
    document.getElementById("loginForm").addEventListener("submit", function (e) {
      const uid = document.getElementById("uid").value.trim();
      const pwd = document.getElementById("pwd").value;
      const msg = document.getElementById("msg");
      if (!/^[A-Za-z0-9]{4,20}$/.test(uid)) {
        msg.textContent = "User ID must be 4–20 letters or digits.";
        e.preventDefault();
      } else if (pwd.length < 8) {
        msg.textContent = "Password must be at least 8 characters.";
        e.preventDefault();
      }
    });
  </script>
</body>
</html>
```

**Note:** client-side validation is for user experience only; the **server must validate again** (attackers can bypass the browser).

---

### Q10. ⭐⭐ Explain the roles of HTML, CSS and JavaScript. Explain the CSS box model.

| Layer | Technology | Role | Example |
|---|---|---|---|
| Structure / content | HTML | What is on the page | Headings, paragraphs, forms, tables |
| Presentation | CSS | How it looks | Colors, fonts, layout, responsiveness |
| Behaviour | JavaScript | How it reacts | Validation, AJAX, dynamic updates |

**Box model:**
```
┌──────────────── margin ────────────────┐
│ ┌────────────── border ──────────────┐ │
│ │ ┌──────────── padding ───────────┐ │ │
│ │ │                                │ │ │
│ │ │            content             │ │ │
│ │ │       (width × height)         │ │ │
│ │ └────────────────────────────────┘ │ │
│ └────────────────────────────────────┘ │
└────────────────────────────────────────┘
```
Total width (content-box) = width + padding-left + padding-right + border-left + border-right + margin-left + margin-right.

**CSS selectors:** element (`p`), class (`.btn`), ID (`#header`), descendant (`div p`), child (`ul > li`), attribute (`input[type="text"]`), pseudo-class (`a:hover`, `li:nth-child(2)`), pseudo-element (`p::first-line`).

**Cascade order:** importance (`!important`) → specificity → source order (later wins).

---

### Q11. ⭐⭐ Explain common web security threats and best practices.

| Threat | Description | Prevention |
|---|---|---|
| **SQL Injection** | Malicious SQL via input | Parameterized queries, ORM, least privilege |
| **XSS** | Injected script runs in users' browsers | Output encoding, CSP, HttpOnly cookies, sanitize HTML |
| **CSRF** | Forged requests using victim's session | Anti-CSRF tokens, SameSite cookies, re-authentication |
| **Broken authentication** | Weak passwords, session fixation | MFA, strong hashing (bcrypt/Argon2), lockout, session regeneration |
| **Broken access control (IDOR)** | `/accounts/1002` accessible by user 1001 | Server-side authorization checks on every request |
| **Sensitive data exposure** | Plain HTTP, weak crypto | HTTPS everywhere, TLS 1.2+, HSTS, encrypt at rest |
| **Clickjacking** | Page embedded in invisible iframe | `X-Frame-Options: DENY` or CSP `frame-ancestors` |
| **Security misconfiguration** | Default passwords, verbose errors, directory listing | Hardening, patching, generic error pages |
| **Unrestricted file upload** | Uploading web shells | Validate type/size, store outside web root, scan |
| **Man-in-the-middle** | Intercepted traffic | HTTPS, HSTS, certificate validation |

**Security headers:** `Strict-Transport-Security`, `Content-Security-Policy`, `X-Content-Type-Options: nosniff`, `X-Frame-Options`, `Referrer-Policy`.

**HTTP vs HTTPS:**

| HTTP | HTTPS |
|---|---|
| Port 80 | Port 443 |
| Plain text | Encrypted with TLS |
| No server authentication | Server authenticated via certificate |
| Vulnerable to sniffing/MITM | Confidentiality + integrity |

---

# Part C: Last-Minute Cheat Sheet

- **WWW** (Tim Berners-Lee, CERN 1989) runs on the **Internet** (TCP/IP, Cerf & Kahn).
- **URL:** scheme://host:port/path?query#fragment. Fragment isn't sent to the server.
- **Architecture:** 2-tier (client-DB) vs 3-tier (presentation, logic, data). P2P has no central server.
- **HTML:** markup, not programming. `<!DOCTYPE html>`. Block (div, p, h1) vs inline (span, a, img). Semantic HTML5: header, nav, main, section, article, aside, footer. `alt` for images. Forms: GET (URL) vs POST (body).
- **CSS:** inline > internal > external (by proximity); specificity inline > ID > class > element. Box model: content → padding → border → margin. Position: static, relative, absolute, fixed, sticky. Flexbox (1-D), Grid (2-D). Media queries → responsive.
- **JavaScript:** dynamic typing, ECMAScript, DOM manipulation, events. `==` (coercion) vs `===` (strict). `typeof null` = "object". `let`/`const` block scope; `var` function scope. `2 + "2"` = "22", `"2" - 1` = 1. Event loop: sync → microtasks (Promise) → macrotasks (setTimeout). AJAX / fetch.
- **HTTP:** stateless, TCP 80; HTTPS 443; HTTP/2 multiplexing; HTTP/3 on QUIC (UDP).
- **Methods:** GET (read), POST (create), PUT (replace), PATCH (partial), DELETE, HEAD (headers), OPTIONS (CORS). Safe: GET, HEAD, OPTIONS. Idempotent: + PUT, DELETE. POST neither.
- **Status codes:** 1xx info · 2xx success (200, 201, 204) · 3xx redirect (301 permanent, 302 temporary, 304 not modified) · 4xx client (400, 401 unauthenticated, 403 forbidden, 404, 405, 409, 429) · 5xx server (500, 502, 503, 504).
- **REST** (Fielding 2000): client-server, stateless, cacheable, uniform interface, layered, code on demand. Nouns + HTTP verbs. SOAP = XML + WSDL + WS-Security.
- **Cookie** (client, 4 KB, HttpOnly/Secure/SameSite) vs **session** (server, session ID in cookie). localStorage persists; sessionStorage per tab.
- **JSON** (compact, typed, arrays, no comments, double quotes) vs **XML** (tags, attributes, namespaces, XSD, verbose; ISO 20022).
- **Web server** (Apache, Nginx, IIS: static, reverse proxy) vs **app server** (Tomcat, JBoss, WebLogic, WebSphere: business logic, transactions).
- **JWT:** header.payload.signature; Base64URL (not encrypted); `Authorization: Bearer`; stateless; short expiry + refresh token.
- **OAuth 2.0** = delegated authorization; **OpenID Connect** = authentication on top.
- **CORS** relaxes the Same-Origin Policy (same scheme + host + port).
- **Security:** SQLi → prepared statements; XSS → encoding + CSP; CSRF → tokens + SameSite; HSTS forces HTTPS; X-Frame-Options stops clickjacking; validate on the server.
