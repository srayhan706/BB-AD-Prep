# 🌍 Web Technology & Internet: Question Bank for Bangladesh Bank AD (ICT)

> **Syllabus basis (from `wholesyllabus.png`, Topic 13):** HTML, CSS, JavaScript Basics · Client-Server Architecture · HTTP Methods · HTTP Status Codes · REST API · Cookies vs Sessions · JSON vs XML · Web Server vs Application Server · Authentication Tokens · Web Security Basics
> (Reference texts: MDN Web Docs; Deitel *Internet & World Wide Web: How to Program*; Jon Duckett *HTML & CSS* and *JavaScript & jQuery*; RFC 9110 (HTTP Semantics); OWASP)
>
> **How to use:** Part A is the MCQ (Preliminary) bank. Click **Answer** to check yourself. Part B is the Written / Problem-solving bank with full model answers. Part C is a cheat sheet for the night before.
>
> ⭐ = very frequently asked  |  🧮 = output prediction / trace problem (written exam favourite)
>
> 🔗 DNS, TCP and the "what happens when you type a URL" flow are in `04 - Computer Networking` (Q24, Q26); SQLi/XSS/CSRF in depth are in `08 - Cyber Security and Cryptography` (Q8).

---

## 📑 Table of Contents

- [Part A: MCQ (Preliminary)](#part-a-mcq-preliminary)
  - [A1. Internet and Client-Server Basics](#a1-internet-and-client-server-basics)
  - [A2. HTML](#a2-html)
  - [A3. CSS](#a3-css)
  - [A4. JavaScript](#a4-javascript)
  - [A5. HTTP Methods, Status Codes, REST](#a5-http-methods-status-codes-rest)
  - [A6. Cookies, Sessions, JSON/XML, Servers, Tokens, Security](#a6-cookies-sessions-jsonxml-servers-tokens-security)
- [Part B: Written & Problem-Solving Questions](#part-b-written--problem-solving-questions)
- [Part C: Last-Minute Cheat Sheet](#part-c-last-minute-cheat-sheet)

---

# Part A: MCQ (Preliminary)

## A1. Internet and Client-Server Basics

**1.** ⭐ The World Wide Web was invented by:
- (a) Vint Cerf
- (b) Tim Berners-Lee
- (c) Bill Gates
- (d) Marc Andreessen

<details><summary>Answer</summary>

**(b) Tim Berners-Lee** at CERN (1989–91): HTML, HTTP, URL, first browser/server. Vint Cerf & Bob Kahn = TCP/IP ("fathers of the Internet"). Andreessen = Mosaic/Netscape.
</details>

**2.** ⭐ Internet vs WWW:
- (a) Same thing
- (b) The Internet is the global network infrastructure; the WWW is a service (hyperlinked documents over HTTP) running on it
- (c) The WWW is older
- (d) The Internet runs on the WWW

<details><summary>Answer</summary>

**(b).** Other Internet services: email (SMTP), FTP, SSH, VoIP.
</details>

**3.** ⭐ In `https://www.bb.org.bd:443/en/index.php?lang=en#top`, the part `?lang=en` is the:
- (a) Path
- (b) Query string
- (c) Fragment
- (d) Port

<details><summary>Answer</summary>

**(b) Query string.** Scheme = https, host = www.bb.org.bd, port = 443, path = /en/index.php, fragment = #top (handled by the browser, not sent to the server).
</details>

**4.** In the client-server model:
- (a) Clients provide resources; servers request them
- (b) Clients send requests; servers process them and send responses
- (c) Both are equal peers always
- (d) There is no network

<details><summary>Answer</summary>

**(b).** Peer-to-peer (P2P): every node is both client and server (BitTorrent).
</details>

**5.** In a 3-tier architecture, the tiers are:
- (a) Presentation, application (business logic), data
- (b) HTML, CSS, JS
- (c) Router, switch, hub
- (d) Client, proxy, cache

<details><summary>Answer</summary>

**(a)** e.g. Browser → application server (Java/PHP/Node) → database server. Benefits: scalability, security (DB not exposed), maintainability.
</details>

**6.** A static web page vs a dynamic web page:
- (a) Static pages are generated per request
- (b) Static pages are fixed files served as-is; dynamic pages are generated at request time (server-side scripts or client-side JS)
- (c) Dynamic pages cannot use databases
- (d) No difference

<details><summary>Answer</summary>

**(b).** Server-side: PHP, ASP.NET, JSP, Node.js, Django. Client-side: JavaScript.
</details>

## A2. HTML

**7.** ⭐ HTML stands for:
- (a) Hyper Text Markup Language
- (b) High Transfer Machine Language
- (c) Hyperlink Text Management Language
- (d) Home Tool Markup Language

<details><summary>Answer</summary>

**(a).** HTML is a **markup** language, not a programming language. Current: HTML5 (Living Standard by WHATWG).
</details>

**8.** ⭐ The correct HTML5 doctype is:
- (a) `<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0//EN">`
- (b) `<!DOCTYPE html>`
- (c) `<doctype html5>`
- (d) `<html5>`

<details><summary>Answer</summary>

**(b).**
</details>

**9.** ⭐ Which tag creates a hyperlink?
- (a) `<link>`
- (b) `<a href="...">`
- (c) `<href>`
- (d) `<url>`

<details><summary>Answer</summary>

**(b) `<a>`** (anchor). `<link>` in `<head>` links external resources (e.g. CSS). `target="_blank"` opens in a new tab.
</details>

**10.** The largest heading tag is:
- (a) `<h6>`
- (b) `<h1>`
- (c) `<heading>`
- (d) `<head>`

<details><summary>Answer</summary>

**(b) `<h1>`** (h1–h6). `<head>` holds metadata (title, meta, link, script), not visible content.
</details>

**11.** ⭐ Which is a block-level element?
- (a) `<span>`
- (b) `<a>`
- (c) `<div>`
- (d) `<img>`

<details><summary>Answer</summary>

**(c) `<div>`** (also p, h1–h6, ul, table, form, section). Inline: span, a, img, strong, em, input.
</details>

**12.** Which attribute provides alternative text for an image (accessibility, SEO)?
- (a) `title`
- (b) `alt`
- (c) `src`
- (d) `name`

<details><summary>Answer</summary>

**(b) `alt`.**
</details>

**13.** Which HTML5 elements are semantic?
- (a) `<div>`, `<span>`
- (b) `<header>`, `<nav>`, `<article>`, `<section>`, `<footer>`, `<aside>`, `<main>`
- (c) `<b>`, `<i>`
- (d) `<font>`, `<center>`

<details><summary>Answer</summary>

**(b).** `<font>` and `<center>` are deprecated (use CSS).
</details>

**14.** ⭐ In a form, which method sends data in the URL?
- (a) POST
- (b) GET
- (c) PUT
- (d) DELETE

<details><summary>Answer</summary>

**(b) GET** (visible, cached, bookmarked, length-limited) → never for passwords. POST sends data in the request body. HTML forms support only GET and POST.
</details>

**15.** The tag for a table row and a table header cell respectively:
- (a) `<td>`, `<th>`
- (b) `<tr>`, `<th>`
- (c) `<row>`, `<head>`
- (d) `<tr>`, `<td>`

<details><summary>Answer</summary>

**(b) `<tr>` and `<th>`.** `<td>` = data cell. `colspan` / `rowspan` merge cells.
</details>

## A3. CSS

**16.** ⭐ CSS stands for:
- (a) Cascading Style Sheets
- (b) Computer Style Sheets
- (c) Creative Style System
- (d) Colorful Style Sheets

<details><summary>Answer</summary>

**(a) Cascading Style Sheets.** Ways to add CSS: inline (`style=""`), internal (`<style>`), external (`<link rel="stylesheet">`).
</details>

**17.** ⭐ Which has the highest specificity?
- (a) Element selector `p`
- (b) Class selector `.note`
- (c) ID selector `#main`
- (d) Universal `*`

<details><summary>Answer</summary>

**(c) ID.** Order: inline style > ID > class/attribute/pseudo-class > element/pseudo-element > universal. `!important` overrides normal rules.
</details>

**18.** ⭐ In the CSS box model, from inside to outside:
- (a) Margin → Border → Padding → Content
- (b) Content → Padding → Border → Margin
- (c) Content → Margin → Padding → Border
- (d) Padding → Content → Border → Margin

<details><summary>Answer</summary>

**(b).** `box-sizing: border-box` makes `width` include padding and border.
</details>

**19.** 🧮 With default `box-sizing: content-box`, an element with `width: 200px; padding: 10px; border: 5px solid; margin: 20px;` occupies a total horizontal space of:
- (a) 200px
- (b) 230px
- (c) 270px
- (d) 250px

<details><summary>Answer</summary>

**(c) 270px:** 200 + 2×10 + 2×5 + 2×20 = 270. Visible box width (without margin) = 230px.
</details>

**20.** Which `position` value positions an element relative to its nearest positioned ancestor?
- (a) static
- (b) relative
- (c) absolute
- (d) fixed

<details><summary>Answer</summary>

**(c) absolute.** relative = offset from its normal position; fixed = relative to the viewport; sticky = toggles between relative and fixed; static = default.
</details>

**21.** `display: none` vs `visibility: hidden`:
- (a) Same
- (b) `display: none` removes the element from layout; `visibility: hidden` hides it but keeps its space
- (c) `visibility: hidden` removes the space
- (d) Both delete the element from the DOM

<details><summary>Answer</summary>

**(b).**
</details>

**22.** Media queries in CSS are used for:
- (a) Playing videos
- (b) Responsive design (styles based on screen width, orientation, etc.)
- (c) Database queries
- (d) Animations only

<details><summary>Answer</summary>

**(b)** e.g. `@media (max-width: 600px) { … }`. Layout systems: **Flexbox** (1-D) and **Grid** (2-D). Frameworks: Bootstrap, Tailwind.
</details>

## A4. JavaScript

**23.** ⭐ JavaScript is primarily a ______ language.
- (a) Compiled, statically typed
- (b) Interpreted/JIT-compiled, dynamically typed, client-side (also server-side with Node.js)
- (c) Markup
- (d) Database query

<details><summary>Answer</summary>

**(b).** Created by Brendan Eich (Netscape, 1995). Standard = ECMAScript. Not related to Java.
</details>

**24.** ⭐ 🧮 Output?
```js
console.log(2 + "2", "2" - 1, "5" * "2");
```
- (a) 4 1 10
- (b) "22" 1 10
- (c) "22" "21" "52"
- (d) NaN 1 10

<details><summary>Answer</summary>

**(b) 22 1 10:** `+` with a string concatenates; `-` and `*` convert strings to numbers.
</details>

**25.** ⭐ `==` vs `===` in JavaScript:
- (a) Same
- (b) `==` compares after type coercion; `===` compares value and type (strict)
- (c) `===` is assignment
- (d) `==` is strict

<details><summary>Answer</summary>

**(b).** `0 == "0"` → true; `0 === "0"` → false; `null == undefined` → true; `null === undefined` → false.
</details>

**26.** 🧮 `typeof null` returns:
- (a) "null"
- (b) "object"
- (c) "undefined"
- (d) "number"

<details><summary>Answer</summary>

**(b) "object"** (a historical bug). `typeof undefined` = "undefined", `typeof NaN` = "number", `typeof []` = "object", `typeof function(){}` = "function".
</details>

**27.** ⭐ `let`, `const` and `var` differ in that:
- (a) `var` is block-scoped
- (b) `let`/`const` are block-scoped; `var` is function-scoped and hoisted (initialized as undefined); `const` cannot be reassigned
- (c) `const` objects cannot have properties changed
- (d) All are identical

<details><summary>Answer</summary>

**(b).** A `const` object's properties can still change (the binding is constant, not the value). `let`/`const` are in the temporal dead zone before declaration.
</details>

**28.** The DOM is:
- (a) A database
- (b) A tree representation of the HTML document that scripts can read and modify
- (c) A CSS framework
- (d) A server

<details><summary>Answer</summary>

**(b) Document Object Model.** e.g. `document.getElementById("x").textContent = "Hi";`, `document.querySelector(".btn").addEventListener("click", fn);`
</details>

**29.** AJAX allows:
- (a) Reloading the whole page for every action
- (b) Exchanging data with the server asynchronously and updating parts of a page without a full reload
- (c) Compiling JavaScript
- (d) Styling pages

<details><summary>Answer</summary>

**(b) Asynchronous JavaScript and XML** (now usually JSON). Modern API: `fetch()` with Promises / `async-await`; older: `XMLHttpRequest`.
</details>

**30.** 🧮 Output?
```js
console.log(1);
setTimeout(() => console.log(2), 0);
Promise.resolve().then(() => console.log(3));
console.log(4);
```
- (a) 1 2 3 4
- (b) 1 4 3 2
- (c) 1 4 2 3
- (d) 1 3 4 2

<details><summary>Answer</summary>

**(b) 1 4 3 2:** synchronous code first; then **microtasks** (Promises) before **macrotasks** (setTimeout). This is the **event loop**.
</details>

## A5. HTTP Methods, Status Codes, REST

**31.** ⭐ HTTP is a ______ protocol.
- (a) Stateful
- (b) Stateless (each request is independent)
- (c) Connection-oriented at the application layer only
- (d) Binary-only

<details><summary>Answer</summary>

**(b) Stateless.** State is maintained with cookies, sessions or tokens. HTTP runs over TCP (port 80); HTTPS over TLS (443); HTTP/3 over QUIC (UDP).
</details>

**32.** ⭐ Which HTTP methods are idempotent?
- (a) POST only
- (b) GET, PUT, DELETE (and HEAD, OPTIONS)
- (c) POST and PATCH
- (d) None

<details><summary>Answer</summary>

**(b).** Idempotent = repeating the request has the same effect as doing it once. **Safe** (no state change) = GET, HEAD, OPTIONS. **POST is neither** (two POSTs may create two payments). PATCH is not guaranteed idempotent.
</details>

**33.** ⭐ To partially update a resource, the appropriate method is:
- (a) PUT
- (b) PATCH
- (c) GET
- (d) HEAD

<details><summary>Answer</summary>

**(b) PATCH.** PUT replaces the whole resource (or creates it at a known URI).
</details>

**34.** HEAD differs from GET in that:
- (a) HEAD returns only the headers, no body
- (b) HEAD deletes the resource
- (c) HEAD is used for uploads
- (d) No difference

<details><summary>Answer</summary>

**(a).** Used to check existence, size, last-modified. OPTIONS returns allowed methods (also used in CORS preflight).
</details>

**35.** ⭐ HTTP status 404 means:
- (a) Internal server error
- (b) Not Found
- (c) Forbidden
- (d) Moved permanently

<details><summary>Answer</summary>

**(b) Not Found.**
</details>

**36.** ⭐ 401 vs 403:
- (a) Same
- (b) 401 Unauthorized = not authenticated (missing/invalid credentials); 403 Forbidden = authenticated but not permitted
- (c) 401 = forbidden; 403 = not found
- (d) Both are server errors

<details><summary>Answer</summary>

**(b).**
</details>

**37.** ⭐ Status code classes: 2xx, 3xx, 4xx, 5xx represent:
- (a) Success, Redirection, Client error, Server error
- (b) Info, Success, Server error, Client error
- (c) Redirection, Success, Server error, Client error
- (d) Success, Client error, Redirection, Server error

<details><summary>Answer</summary>

**(a).** 1xx = Informational (100 Continue, 101 Switching Protocols).
</details>

**38.** Which status code is returned after successfully creating a resource with POST?
- (a) 200 OK
- (b) 201 Created
- (c) 204 No Content
- (d) 202 Accepted

<details><summary>Answer</summary>

**(b) 201 Created** (often with a `Location` header). 204 = success with no body (e.g. DELETE). 202 = accepted for asynchronous processing.
</details>

**39.** 301 vs 302:
- (a) 301 = permanent redirect; 302 = temporary redirect
- (b) 301 = temporary; 302 = permanent
- (c) Both are errors
- (d) 301 = not modified

<details><summary>Answer</summary>

**(a).** 304 = Not Modified (use cached copy). 307/308 = temporary/permanent redirects that preserve the method.
</details>

**40.** 🧮 A server overloaded or under maintenance should return:
- (a) 500
- (b) 502
- (c) 503
- (d) 504

<details><summary>Answer</summary>

**(c) 503 Service Unavailable.** 500 = generic internal error; 502 Bad Gateway = proxy got an invalid response from upstream; 504 Gateway Timeout = upstream didn't respond in time. 429 = Too Many Requests (rate limiting).
</details>

**41.** ⭐ REST stands for:
- (a) Remote Execution Server Technology
- (b) Representational State Transfer
- (c) Reliable Encrypted Secure Transport
- (d) Request State Transfer

<details><summary>Answer</summary>

**(b)** (Roy Fielding, 2000). Constraints: client-server, **stateless**, cacheable, uniform interface, layered system, code on demand (optional).
</details>

**42.** 🧮 The most RESTful endpoint to delete account 42 is:
- (a) `GET /deleteAccount?id=42`
- (b) `POST /accounts/delete/42`
- (c) `DELETE /accounts/42`
- (d) `PUT /accounts?delete=42`

<details><summary>Answer</summary>

**(c).** Use **nouns** for resources, HTTP **methods** for actions, plural collections, hierarchy (`/customers/7/accounts`).
</details>

**43.** SOAP differs from REST in that SOAP:
- (a) Uses only JSON
- (b) Is a protocol using XML envelopes with strict contracts (WSDL) and built-in standards like WS-Security
- (c) Is always faster
- (d) Is an architectural style without a standard

<details><summary>Answer</summary>

**(b).** REST is lighter, uses JSON/XML, HTTP verbs and caching. SOAP still appears in banking/enterprise integrations. **GraphQL** = query language letting clients request exactly the fields they need.
</details>

## A6. Cookies, Sessions, JSON/XML, Servers, Tokens, Security

**44.** ⭐ Cookies are stored on the ______, sessions are stored on the ______.
- (a) Server; client
- (b) Client (browser); server
- (c) Both on the server
- (d) Both on the client

<details><summary>Answer</summary>

**(b).** Usually only the session ID travels in a cookie. Cookie size limit ≈ 4 KB.
</details>

**45.** ⭐ The cookie attribute that prevents JavaScript from reading the cookie is:
- (a) Secure
- (b) HttpOnly
- (c) SameSite
- (d) Expires

<details><summary>Answer</summary>

**(b) HttpOnly** (mitigates XSS cookie theft). Secure = sent only over HTTPS. SameSite (Strict/Lax/None) = mitigates CSRF. Expires/Max-Age = persistent cookie (else session cookie).
</details>

**46.** localStorage vs sessionStorage:
- (a) Same
- (b) localStorage persists until cleared; sessionStorage is cleared when the tab closes
- (c) sessionStorage is sent to the server automatically
- (d) localStorage is server-side

<details><summary>Answer</summary>

**(b).** Neither is sent automatically with requests (cookies are). ~5–10 MB. Never store sensitive tokens there if XSS is a risk.
</details>

**47.** ⭐ Which is valid JSON?
- (a) `{name: 'Rahim', age: 30}`
- (b) `{"name": "Rahim", "age": 30}`
- (c) `{"name": "Rahim", "age": 30,}`
- (d) `<name>Rahim</name>`

<details><summary>Answer</summary>

**(b).** JSON keys and strings need **double quotes**; no trailing commas; no comments. Types: string, number, boolean, null, object, array.
</details>

**48.** XML differs from JSON in that XML:
- (a) Is more compact
- (b) Uses tags, supports attributes, namespaces and schema validation (XSD), but is more verbose
- (c) Cannot represent hierarchy
- (d) Is only for JavaScript

<details><summary>Answer</summary>

**(b).** ISO 20022 banking messages (used by modern RTGS/SWIFT MX) are XML.
</details>

**49.** ⭐ Apache HTTP Server and Nginx are primarily ______; Apache Tomcat, JBoss/WildFly and WebLogic are ______.
- (a) Application servers; web servers
- (b) Web servers (static content, HTTP, reverse proxy); application servers (run business logic, Java EE/servlets)
- (c) Databases; caches
- (d) Both are browsers

<details><summary>Answer</summary>

**(b).** (Tomcat is technically a servlet container.) IIS = Microsoft web server.
</details>

**50.** ⭐ A JWT (JSON Web Token) consists of:
- (a) Username and password
- (b) Header.Payload.Signature (Base64URL-encoded)
- (c) Session ID only
- (d) An encrypted cookie always

<details><summary>Answer</summary>

**(b).** The payload is only **encoded, not encrypted** → never put secrets in it. The signature (HMAC or RSA/ECDSA) ensures integrity. Sent as `Authorization: Bearer <token>`.
</details>

**51.** OAuth 2.0 is primarily a framework for:
- (a) Encryption
- (b) Delegated authorization (granting third-party apps limited access without sharing passwords)
- (c) Email delivery
- (d) Compressing data

<details><summary>Answer</summary>

**(b).** **OpenID Connect** adds authentication (ID token) on top of OAuth 2.0. "Login with Google" = OIDC.
</details>

**52.** CORS (Cross-Origin Resource Sharing) is:
- (a) An attack
- (b) A browser mechanism that lets a server specify which other origins may access its resources (relaxing the Same-Origin Policy)
- (c) A CSS feature
- (d) A database

<details><summary>Answer</summary>

**(b).** Header: `Access-Control-Allow-Origin`. Same origin = same scheme + host + port.
</details>

**53.** The HTTP header that tells browsers to always use HTTPS for a domain is:
- (a) Content-Type
- (b) Strict-Transport-Security (HSTS)
- (c) Cache-Control
- (d) Accept

<details><summary>Answer</summary>

**(b) HSTS.** Other security headers: Content-Security-Policy, X-Frame-Options (clickjacking), X-Content-Type-Options: nosniff, Referrer-Policy.
</details>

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
