# 🌍 Client-Server Architecture, Web Programming & Internet: Preliminary MCQ Bank for Bangladesh Bank AD (ICT)

> **Syllabus basis:** Bangladesh Bank circular 95/2026 lists *Client Server Architecture and Web Programming; Internet, Web Technology* in the ICT syllabus (Preliminary ICT = 70 marks of 100). Detailed sub-topics: HTML, CSS, JS · Client-Server · HTTP methods, status codes · REST API · Cookies vs Sessions · JSON vs XML · Web vs App server · Auth tokens · Web security
> (Reference texts: MDN Web Docs; Robert W. Sebesta *Programming the World Wide Web*)
>
> **How to use:** Part A is the core bank carried over from the topic notes; Part B is a newer practice set. Attempt each question before reading its green **Answer** box. Marking: +1 per correct answer, −0.25 per wrong answer.
>
> ⭐ = very frequently asked (⭐⭐/⭐⭐⭐ for higher priority)  |  🧮 = numerical / trace problem  |  📜 = asked in a previous exam (source in brackets after the question)

---

## 📑 Table of Contents

- [Part A: Core MCQs](#part-a-core-mcqs)
  - [A1. Internet and Client-Server Basics](#a1-internet-and-client-server-basics)
  - [A2. HTML](#a2-html)
  - [A3. CSS](#a3-css)
  - [A4. JavaScript](#a4-javascript)
  - [A5. HTTP Methods, Status Codes, REST](#a5-http-methods-status-codes-rest)
  - [A6. Cookies, Sessions, JSON/XML, Servers, Tokens, Security](#a6-cookies-sessions-jsonxml-servers-tokens-security)
- [Part B: Practice Set](#part-b-practice-set)
  - [B1. Internet and Client-Server Architecture](#b1-internet-and-client-server-architecture)
  - [B2. HTML](#b2-html)
  - [B3. CSS](#b3-css)
  - [B4. JavaScript](#b4-javascript)
  - [B5. HTTP, REST and APIs](#b5-http-rest-and-apis)
  - [B6. Server-side Programming, State and Authentication](#b6-server-side-programming-state-and-authentication)
  - [B7. Previous-Exam Questions](#b7-previous-exam-questions)

---

# Part A: Core MCQs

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

# Part B: Practice Set

## B1. Internet and Client-Server Architecture

**54.** ⭐ The forerunner of the Internet, **ARPANET**, became operational in:
- (a) 1957
- (b) 1969
- (c) 1983
- (d) 1991

<details><summary>Answer</summary>

**(b) 1969:** ARPANET switched to TCP/IP on 1 January 1983, often called the "birth" of the Internet. The WWW was proposed in 1989 and opened to the public in 1991.
</details>

**55.** ⭐ Bangladesh first connected to the Internet (via VSAT) in:
- (a) 1993
- (b) 1996
- (c) 2000
- (d) 2006

<details><summary>Answer</summary>

**(b) 1996:** It connected in June 1996 over VSAT. The first submarine cable link (SEA-ME-WE 4) came in 2006, and the second (SEA-ME-WE 5) in 2017.
</details>

**56.** The first widely popular **graphical** web browser (1993) was:
- (a) Netscape Navigator
- (b) Mosaic
- (c) Internet Explorer
- (d) Opera

<details><summary>Answer</summary>

**(b) Mosaic:** Mosaic was built at NCSA by Marc Andreessen, who then created Netscape. Tim Berners-Lee's first browser was named WorldWideWeb (later Nexus).
</details>

**57.** ⭐ The default ports of HTTP and HTTPS are:
- (a) 8080 and 443
- (b) 80 and 443
- (c) 80 and 8443
- (d) 21 and 22

<details><summary>Answer</summary>

**(b) 80 and 443:** 21 = FTP control, 22 = SSH, 8080 = a common alternative HTTP port.
</details>

**58.** The relationship between URL and URI is:
- (a) They are unrelated
- (b) Every URL is a URI that also tells **where** to find the resource
- (c) Every URI is a URL
- (d) A URL is an email address

<details><summary>Answer</summary>

**(b) Every URL is a URI that also tells **where** to find the resource:** A URN names a resource without a location (e.g. `urn:isbn:…`). URL and URN are both kinds of URI.
</details>

**59.** A **thin client** is one that:
- (a) Does most processing locally
- (b) Relies on a server for most processing; the client mainly displays results
- (c) Has no network connection
- (d) Stores the entire database

<details><summary>Answer</summary>

**(b) Relies on a server for most processing; the client mainly displays results:** A web browser running a web app is a typical thin client. A thick (fat) client, such as desktop accounting software, processes locally.
</details>

**60.** In a **peer-to-peer** network, unlike client-server:
- (a) A central server controls everything
- (b) Each node can act as both client and server
- (c) Only one client exists
- (d) Security is centrally managed

<details><summary>Answer</summary>

**(b) Each node can act as both client and server:** Examples: BitTorrent and blockchain networks. Client-server centralises data and control, which makes backup and security easier.
</details>

**61.** The country-code top-level domain (ccTLD) of Bangladesh, managed by BTCL, is:
- (a) .bn
- (b) .bd
- (c) .bg
- (d) .ban

<details><summary>Answer</summary>

**(b) .bd:** .bn = Brunei, .bg = Bulgaria. Government sites use .gov.bd (e.g. bb.org.bd for Bangladesh Bank).
</details>

**62.** The organisation that coordinates domain names and IP address allocation globally is:
- (a) W3C
- (b) IETF
- (c) ICANN (through IANA)
- (d) ISO

<details><summary>Answer</summary>

**(c) ICANN (through IANA):** W3C sets web standards (HTML, CSS); IETF publishes Internet protocol standards as RFCs; APNIC allocates IPs in the Asia-Pacific region.
</details>

**63.** **BDIX** in Bangladesh is a(n):
- (a) Mobile operator
- (b) Internet Exchange Point where local ISPs exchange domestic traffic
- (c) Stock exchange
- (d) Submarine cable

<details><summary>Answer</summary>

**(b) Internet Exchange Point where local ISPs exchange domestic traffic:** Exchanging local traffic locally lowers latency and saves international bandwidth.
</details>

**64.** ⭐ Web 2.0 is characterised by:
- (a) Static read-only pages
- (b) User-generated content, social media and interactive "read-write" sites
- (c) Only blockchain-based apps
- (d) Text-only browsing

<details><summary>Answer</summary>

**(b) User-generated content, social media and interactive "read-write" sites:** Web 1.0 = static, read-only. Web 3.0 = semantic and/or decentralised (blockchain) web.
</details>

**65.** A private network that uses Internet technologies but is accessible only to an organisation's **employees** is a(n):
- (a) Extranet
- (b) Intranet
- (c) Internet
- (d) Darknet

<details><summary>Answer</summary>

**(b) Intranet:** An extranet extends part of an intranet to selected outsiders such as partners and suppliers.
</details>

**66.** A **reverse proxy** (e.g. Nginx in front of app servers):
- (a) Hides clients from servers
- (b) Sits in front of servers, receiving client requests and forwarding them; used for load balancing, TLS termination and caching
- (c) Is the same as a VPN
- (d) Runs inside the browser

<details><summary>Answer</summary>

**(b) Sits in front of servers, receiving client requests and forwarding them; used for load balancing, TLS termination and caching:** A forward proxy acts for **clients** (e.g. an office web proxy).
</details>

**67.** ⭐ A **CDN (Content Delivery Network)** improves performance by:
- (a) Compressing the database
- (b) Caching content on edge servers geographically close to users
- (c) Encrypting all traffic
- (d) Assigning IP addresses

<details><summary>Answer</summary>

**(b) Caching content on edge servers geographically close to users:** Examples: Cloudflare, Akamai, Amazon CloudFront. It also absorbs DDoS traffic.
</details>

**68.** The rendering engine of Google Chrome is:
- (a) Gecko
- (b) WebKit
- (c) Blink
- (d) Trident

<details><summary>Answer</summary>

**(c) Blink:** Gecko = Firefox, WebKit = Safari, Trident = old Internet Explorer. Chrome's JavaScript engine is V8.
</details>

**69.** **Middleware** in a client-server system is:
- (a) The CPU of the server
- (b) Software that connects applications, providing communication, messaging, transactions and similar services between tiers
- (c) The browser cache
- (d) The network cable

<details><summary>Answer</summary>

**(b) Software that connects applications, providing communication, messaging, transactions and similar services between tiers:** Examples: message queues (RabbitMQ, IBM MQ), application servers and API gateways.
</details>

**70.** The main advantage of an **n-tier** architecture over a 2-tier one is:
- (a) Fewer servers
- (b) Better scalability, security and maintainability, since each tier can change or scale independently
- (c) No need for a database
- (d) Faster development for tiny apps

<details><summary>Answer</summary>

**(b) Better scalability, security and maintainability, since each tier can change or scale independently:** The database is not exposed directly to clients, and business logic is reused across clients.
</details>

## B2. HTML

**71.** ⭐ Which HTML element is a **void (empty)** element with no closing tag?
- (a) `<p>`
- (b) `<div>`
- (c) `<img>`
- (d) `<span>`

<details><summary>Answer</summary>

**(c) `<img>`:** Other void elements: `<br>`, `<hr>`, `<input>`, `<meta>`, `<link>`.
</details>

**72.** ⭐ To open a link in a **new tab**, use:
- (a) `target="_self"`
- (b) `target="_blank"`
- (c) `rel="new"`
- (d) `href="new"`

<details><summary>Answer</summary>

**(b) `target="_blank"`:** Add `rel="noopener noreferrer"` for security, so the new page cannot control the opener.
</details>

**73.** Merging two **columns** of a table cell uses the attribute:
- (a) `rowspan="2"`
- (b) `colspan="2"`
- (c) `merge="2"`
- (d) `span="col"`

<details><summary>Answer</summary>

**(b) `colspan="2"`:** `rowspan` merges cells vertically.
</details>

**74.** The `<form>` attribute that specifies **where** the data is sent is:
- (a) `method`
- (b) `action`
- (c) `target`
- (d) `name`

<details><summary>Answer</summary>

**(b) `action`:** `method` is GET or POST. File uploads also need `enctype="multipart/form-data"` together with POST.
</details>

**75.** The input type that gives built-in validation of email addresses is:
- (a) `type="text"`
- (b) `type="email"`
- (c) `type="mail"`
- (d) `type="url"`

<details><summary>Answer</summary>

**(b) `type="email"`:** HTML5 also added `number`, `date`, `tel`, `range` and `color`. Server-side validation is still required.
</details>

**76.** ⭐ The `id` and `class` attributes differ in that:
- (a) `id` must be unique in a page; `class` can be shared by many elements
- (b) `class` must be unique
- (c) Both must be unique
- (d) `id` is only for CSS

<details><summary>Answer</summary>

**(a) `id` must be unique in a page; `class` can be shared by many elements:** CSS selects them with `#id` and `.class`; JavaScript uses `getElementById` and `getElementsByClassName`/`querySelectorAll`.
</details>

**77.** Which element is **obsolete** in HTML5 (use CSS instead)?
- (a) `<section>`
- (b) `<font>`
- (c) `<nav>`
- (d) `<video>`

<details><summary>Answer</summary>

**(b) `<font>`:** `<center>`, `<big>` and `<frame>` are also obsolete. `<section>`, `<nav>` and `<video>` are new in HTML5.
</details>

**78.** The HTML5 element used to draw graphics with JavaScript (pixel-based) is:
- (a) `<svg>`
- (b) `<canvas>`
- (c) `<graphic>`
- (d) `<draw>`

<details><summary>Answer</summary>

**(b) `<canvas>`:** SVG is vector-based and lives in the DOM; canvas is a bitmap drawn through script.
</details>

**79.** `<strong>` differs from `<b>` in that:
- (a) `<strong>` is larger
- (b) `<strong>` marks semantic importance; `<b>` is only stylistic bold
- (c) `<b>` is obsolete
- (d) They are identical in meaning

<details><summary>Answer</summary>

**(b) `<strong>` marks semantic importance; `<b>` is only stylistic bold:** Screen readers may emphasise `<strong>`. Likewise, `<em>` is semantic emphasis while `<i>` is stylistic.
</details>

**80.** The HTML entity for the `<` character is:
- (a) `&gt;`
- (b) `&lt;`
- (c) `&amp;`
- (d) `&nbsp;`

<details><summary>Answer</summary>

**(b) `&lt;`:** `&gt;` = `>`, `&amp;` = `&`, `&nbsp;` = non-breaking space. Escaping these characters prevents broken markup and XSS.
</details>

**81.** The meta tag that makes a page **scale properly on mobile** devices is:
- (a) `<meta charset="UTF-8">`
- (b) `<meta name="viewport" content="width=device-width, initial-scale=1">`
- (c) `<meta name="robots">`
- (d) `<meta http-equiv="refresh">`

<details><summary>Answer</summary>

**(b) `<meta name="viewport" content="width=device-width, initial-scale=1">`:** Without it, phones render the page at desktop width and shrink it.
</details>

**82.** The `defer` attribute on `<script src="app.js" defer>`:
- (a) Runs the script before the HTML is parsed
- (b) Downloads the script in parallel and runs it after the HTML is parsed, in order
- (c) Prevents the script from running
- (d) Runs the script on another server

<details><summary>Answer</summary>

**(b) Downloads the script in parallel and runs it after the HTML is parsed, in order:** `async` also downloads in parallel, but runs the script as soon as it arrives, in no guaranteed order.
</details>

**83.** Clicking a `<label for="email">` focuses the input whose:
- (a) `name="email"`
- (b) `id="email"`
- (c) `class="email"`
- (d) `type="email"`

<details><summary>Answer</summary>

**(b) `id="email"`:** Linking labels to inputs also improves accessibility for screen readers.
</details>

**84.** The HTML element that creates a **drop-down list** is:
- (a) `<list>`
- (b) `<select>` with `<option>` children
- (c) `<dropdown>`
- (d) `<input type="list">`

<details><summary>Answer</summary>

**(b) `<select>` with `<option>` children:** `<datalist>` gives autocomplete suggestions for a text input.
</details>

**85.** An HTML comment is written as:
- (a) `// comment`
- (b) `/* comment */`
- (c) `<!-- comment -->`
- (d) `# comment`

<details><summary>Answer</summary>

**(c) `<!-- comment -->`:** `/* */` is a CSS (and JavaScript) comment; `//` is a JavaScript line comment.
</details>

## B3. CSS

**86.** External CSS is linked to an HTML page using:
- (a) `<style src="style.css">`
- (b) `<link rel="stylesheet" href="style.css">`
- (c) `<css href="style.css">`
- (d) `<script href="style.css">`

<details><summary>Answer</summary>

**(b) `<link rel="stylesheet" href="style.css">`:** Internal CSS goes in a `<style>` element; inline CSS goes in a `style=""` attribute (highest specificity).
</details>

**87.** ⭐ The CSS selector `div > p` selects:
- (a) All `<p>` inside a `<div>` at any depth
- (b) `<p>` elements that are **direct children** of a `<div>`
- (c) The `<p>` immediately after a `<div>`
- (d) `<div>` elements inside `<p>`

<details><summary>Answer</summary>

**(b) `<p>` elements that are **direct children** of a `<div>`:** `div p` (with a space) = any descendant; `div + p` = adjacent sibling; `div ~ p` = any following sibling.
</details>

**88.** ⭐ 🧮 Which selector wins for the same element: `#nav .item a` or `.menu .item a.link`?
- (a) `.menu .item a.link`, because it has more classes
- (b) `#nav .item a`, because an ID outweighs any number of classes
- (c) Whichever comes last
- (d) Neither applies

<details><summary>Answer</summary>

**(b) `#nav .item a`, because an ID outweighs any number of classes:** Specificity is (IDs, classes, elements): (1, 1, 1) beats (0, 3, 1). Source order matters only when specificity ties.
</details>

**89.** `:hover` and `::before` are, respectively:
- (a) A pseudo-element and a pseudo-class
- (b) A pseudo-class and a pseudo-element
- (c) Both pseudo-classes
- (d) Both attribute selectors

<details><summary>Answer</summary>

**(b) A pseudo-class and a pseudo-element:** A pseudo-class matches a state (`:hover`, `:focus`, `:nth-child`); a pseudo-element styles a part (`::before`, `::after`, `::first-line`).
</details>

**90.** ⭐ In Flexbox (`flex-direction: row`), `justify-content` aligns items along the ______ and `align-items` along the ______.
- (a) Cross axis; main axis
- (b) Main axis (horizontal); cross axis (vertical)
- (c) Vertical; horizontal always
- (d) Grid rows; grid columns

<details><summary>Answer</summary>

**(b) Main axis (horizontal); cross axis (vertical):** With `flex-direction: column` the axes swap.
</details>

**91.** CSS **Grid** differs from Flexbox in that Grid is:
- (a) One-dimensional
- (b) Two-dimensional (rows and columns together)
- (c) Only for text
- (d) Deprecated

<details><summary>Answer</summary>

**(b) Two-dimensional (rows and columns together):** Flexbox lays out in one direction at a time. Grid suits whole-page layouts, Flexbox suits components.
</details>

**92.** 🧮 If the root font size is 16px, `2rem` equals:
- (a) 2px
- (b) 16px
- (c) 32px
- (d) Depends on the parent element

<details><summary>Answer</summary>

**(c) 32px:** `rem` is relative to the root (`html`) font size; `em` is relative to the parent element's font size; `vw` is 1% of the viewport width.
</details>

**93.** ⭐ 🧮 With `box-sizing: border-box`, an element with `width: 200px; padding: 10px; border: 5px solid` has a content width of:
- (a) 200px
- (b) 230px
- (c) 170px
- (d) 185px

<details><summary>Answer</summary>

**(c) 170px:** With border-box, the 200px includes padding and border: 200 − 2(10) − 2(5) = 170px. The total rendered width stays 200px.
</details>

**94.** `z-index` works only on elements that:
- (a) Are inline
- (b) Are positioned (relative, absolute, fixed or sticky) or are flex/grid items
- (c) Have a background colour
- (d) Are images

<details><summary>Answer</summary>

**(b) Are positioned (relative, absolute, fixed or sticky) or are flex/grid items:** A higher z-index stacks on top, within the same stacking context.
</details>

**95.** `position: fixed` places an element relative to the:
- (a) Parent element
- (b) Viewport, so it stays put when the page scrolls
- (c) Document's top
- (d) Nearest sibling

<details><summary>Answer</summary>

**(b) Viewport, so it stays put when the page scrolls:** `sticky` scrolls normally until it reaches a threshold, then sticks.
</details>

**96.** Which CSS property is **inherited** by child elements by default?
- (a) `border`
- (b) `margin`
- (c) `color`
- (d) `padding`

<details><summary>Answer</summary>

**(c) `color`:** Text properties (color, font-family, font-size, line-height) are inherited; box properties are not.
</details>

**97.** 🧮 Two stacked block elements have `margin-bottom: 20px` and `margin-top: 30px`. The vertical gap between them is:
- (a) 50px
- (b) 30px
- (c) 20px
- (d) 10px

<details><summary>Answer</summary>

**(b) 30px:** Adjacent vertical margins **collapse** to the larger one. Horizontal margins and flex/grid items do not collapse.
</details>

**98.** `rgba(0, 0, 0, 0.5)` represents:
- (a) Opaque black
- (b) 50% transparent black
- (c) White
- (d) Grey with 5% opacity

<details><summary>Answer</summary>

**(b) 50% transparent black:** The fourth value is the alpha channel (0 = transparent, 1 = opaque).
</details>

**99.** Sass and Less are:
- (a) JavaScript frameworks
- (b) CSS preprocessors (variables, nesting, mixins) that compile to CSS
- (c) Web servers
- (d) Image formats

<details><summary>Answer</summary>

**(b) CSS preprocessors (variables, nesting, mixins) that compile to CSS:** Bootstrap and Tailwind are CSS frameworks.
</details>

## B4. JavaScript

**100.** ⭐ 🧮 `console.log(0.1 + 0.2 === 0.3);` prints:
- (a) true
- (b) false
- (c) undefined
- (d) NaN

<details><summary>Answer</summary>

**(b) false:** Binary floating point gives 0.30000000000000004. Compare with a tolerance, or work in integer paisa/cents for money.
</details>

**101.** ⭐ 🧮 `console.log("5" + 3, "5" - 3);` prints:
- (a) `8 2`
- (b) `53 2`
- (c) `53 53`
- (d) `8 8`

<details><summary>Answer</summary>

**(b) `53 2`:** `+` with a string concatenates; `-` converts both operands to numbers.
</details>

**102.** 🧮 `typeof NaN` and `typeof []` return:
- (a) "NaN" and "array"
- (b) "number" and "object"
- (c) "undefined" and "object"
- (d) "number" and "array"

<details><summary>Answer</summary>

**(b) "number" and "object":** Use `Number.isNaN(x)` and `Array.isArray(x)` for reliable checks. `typeof null` is also "object" (a historical bug).
</details>

**103.** ⭐ 🧮 What does this print?
```js
console.log(x);
var x = 5;
```
- (a) 5
- (b) undefined
- (c) ReferenceError
- (d) null

<details><summary>Answer</summary>

**(b) undefined:** The `var` declaration is hoisted (initialised to undefined), but the assignment is not. With `let` or `const`, accessing the variable before its declaration throws a ReferenceError (temporal dead zone).
</details>

**104.** 🧮 Does this code run without error?
```js
const arr = [1, 2, 3];
arr.push(4);
```
- (a) No, `const` arrays cannot change
- (b) Yes; `const` prevents re-binding the variable, not mutating the object
- (c) Only in strict mode
- (d) Only with `let`

<details><summary>Answer</summary>

**(b) Yes; `const` prevents re-binding the variable, not mutating the object:** `arr = [5]` would throw a TypeError. Use `Object.freeze` to make the object immutable.
</details>

**105.** ⭐ 🧮 `[1, 2, 3, 4].reduce((a, b) => a + b, 0)` returns:
- (a) [1, 2, 3, 4]
- (b) 10
- (c) 24
- (d) "1234"

<details><summary>Answer</summary>

**(b) 10:** `reduce` folds the array into one value: 0 + 1 + 2 + 3 + 4. `map` transforms every element; `filter` keeps the matches.
</details>

**106.** 🧮 `[10, 1, 2].sort()` returns:
- (a) [1, 2, 10]
- (b) [1, 10, 2]
- (c) [10, 2, 1]
- (d) [2, 1, 10]

<details><summary>Answer</summary>

**(b) [1, 10, 2]:** The default sort compares elements as **strings** ("1" < "10" < "2"). Use `.sort((a, b) => a - b)` for numbers.
</details>

**107.** ⭐ 🧮 What is printed?
```js
console.log(1);
setTimeout(() => console.log(2), 0);
Promise.resolve().then(() => console.log("p"));
console.log(3);
```
- (a) 1 2 p 3
- (b) 1 3 2 p
- (c) 1 3 p 2
- (d) 1 p 3 2

<details><summary>Answer</summary>

**(c) 1 3 p 2:** Synchronous code runs first (1, 3). Then the microtask queue (promise callbacks: p), then the macrotask queue (timers: 2), even with a 0 ms delay.
</details>

**108.** 🧮 `null == undefined` and `null === undefined` give:
- (a) true, true
- (b) true, false
- (c) false, false
- (d) false, true

<details><summary>Answer</summary>

**(b) true, false:** Loose equality treats null and undefined as equal to each other only; strict equality also compares types.
</details>

**109.** 🧮 Which value is **truthy** in JavaScript?
- (a) `0`
- (b) `""`
- (c) `"0"`
- (d) `NaN`

<details><summary>Answer</summary>

**(c) `"0"`:** Any non-empty string is truthy, as are `[]` and `{}`. The falsy values are false, 0, -0, 0n, "", null, undefined and NaN.
</details>

**110.** 🧮 `parseInt("08abc")` and `Number("08abc")` return:
- (a) 8 and 8
- (b) 8 and NaN
- (c) NaN and NaN
- (d) 0 and NaN

<details><summary>Answer</summary>

**(b) 8 and NaN:** `parseInt` reads digits until the first invalid character; `Number` requires the whole string to be numeric.
</details>

**111.** A **closure** in JavaScript is:
- (a) A way to close the browser
- (b) A function that remembers variables from the scope where it was created, even after that scope has finished
- (c) A syntax error
- (d) An immediately-invoked object

<details><summary>Answer</summary>

**(b) A function that remembers variables from the scope where it was created, even after that scope has finished:** Closures are used for private state, counters, event handlers and module patterns.
</details>

**112.** Inside an **arrow function**, `this` refers to:
- (a) The arrow function itself
- (b) The `this` of the enclosing (lexical) scope
- (c) Always the global object
- (d) The event target always

<details><summary>Answer</summary>

**(b) The `this` of the enclosing (lexical) scope:** Arrow functions do not bind their own `this` or `arguments`, so they are unsuitable as object methods that need `this`.
</details>

**113.** `JSON.stringify(obj)` and `JSON.parse(str)` respectively:
- (a) Parse JSON; convert an object to a string
- (b) Convert an object to a JSON string; convert a JSON string to an object
- (c) Both validate JSON
- (d) Both send JSON to a server

<details><summary>Answer</summary>

**(b) Convert an object to a JSON string; convert a JSON string to an object:** Use them for `fetch` request bodies, `localStorage` and API responses.
</details>

**114.** The recommended way to attach a click handler that allows **multiple** handlers on one element is:
- (a) `el.onclick = fn`
- (b) `el.addEventListener("click", fn)`
- (c) `<button click="fn">`
- (d) `el.click(fn)`

<details><summary>Answer</summary>

**(b) `el.addEventListener("click", fn)`:** Assigning `onclick` replaces any previous handler.
</details>

**115.** **Node.js** is:
- (a) A browser
- (b) A JavaScript runtime built on Chrome's V8 engine for running JS outside the browser (e.g. servers)
- (c) A database
- (d) A CSS framework

<details><summary>Answer</summary>

**(b) A JavaScript runtime built on Chrome's V8 engine for running JS outside the browser (e.g. servers):** Node.js uses non-blocking, event-driven I/O. npm is its package manager, and Express is a popular web framework.
</details>

**116.** ⭐ ES6 (ECMAScript 2015) introduced:
- (a) `var` and `function`
- (b) `let`/`const`, arrow functions, classes, promises, template literals and modules
- (c) jQuery
- (d) The DOM

<details><summary>Answer</summary>

**(b) `let`/`const`, arrow functions, classes, promises, template literals and modules:** Before ES6, JavaScript had only `var` and function scope.
</details>

**117.** ⭐ React is a JavaScript **library** for building user interfaces, maintained by:
- (a) Google
- (b) Meta (Facebook)
- (c) Microsoft
- (d) Apple

<details><summary>Answer</summary>

**(b) Meta (Facebook):** Angular is maintained by Google, and Vue is community-led (Evan You). React uses a virtual DOM and components.
</details>

## B5. HTTP, REST and APIs

**118.** ⭐ HTTP status **204** means:
- (a) Created
- (b) No Content: success with no body to return
- (c) Not Modified
- (d) Accepted for later processing

<details><summary>Answer</summary>

**(b) No Content: success with no body to return:** 201 = Created, 202 = Accepted (asynchronous), 304 = Not Modified.
</details>

**119.** ⭐ HTTP status **500** vs **502** vs **504**:
- (a) Client error; not found; forbidden
- (b) Internal server error; bad gateway (invalid upstream response); gateway timeout (upstream too slow)
- (c) All mean "service unavailable"
- (d) Redirects

<details><summary>Answer</summary>

**(b) Internal server error; bad gateway (invalid upstream response); gateway timeout (upstream too slow):** 502 and 504 come from proxies or load balancers when the backend misbehaves. 503 = Service Unavailable.
</details>

**120.** A response of **304 Not Modified** is used for:
- (a) Redirects
- (b) Caching: the client's cached copy (checked via ETag or Last-Modified) is still valid
- (c) Authentication
- (d) Errors

<details><summary>Answer</summary>

**(b) Caching: the client's cached copy (checked via ETag or Last-Modified) is still valid:** The client sends `If-None-Match` or `If-Modified-Since`; the server replies 304 with no body.
</details>

**121.** The status code for **rate limiting** ("too many requests") is:
- (a) 403
- (b) 409
- (c) 429
- (d) 503

<details><summary>Answer</summary>

**(c) 429:** It often comes with a `Retry-After` header. 409 = Conflict (e.g. a duplicate resource or version clash).
</details>

**122.** 🧮 A client sends DELETE to an endpoint that supports only GET and POST. The correct response is:
- (a) 400 Bad Request
- (b) 404 Not Found
- (c) 405 Method Not Allowed
- (d) 501 Not Implemented

<details><summary>Answer</summary>

**(c) 405 Method Not Allowed:** The response includes an `Allow: GET, POST` header.
</details>

**123.** ⭐ Which HTTP methods are **safe** (they should not change server state)?
- (a) GET, HEAD, OPTIONS
- (b) POST, PUT
- (c) PUT, DELETE
- (d) PATCH, POST

<details><summary>Answer</summary>

**(a) GET, HEAD, OPTIONS:** All safe methods are idempotent, but PUT and DELETE are idempotent without being safe. POST is neither.
</details>

**124.** Browsers send an **OPTIONS** request before certain cross-origin requests. This is called:
- (a) A handshake
- (b) A CORS preflight request
- (c) A redirect
- (d) A DNS lookup

<details><summary>Answer</summary>

**(b) A CORS preflight request:** The server answers with `Access-Control-Allow-Origin`, `-Methods` and `-Headers`.
</details>

**125.** The request header that tells the server **which format the client wants** in the response is:
- (a) `Content-Type`
- (b) `Accept`
- (c) `Host`
- (d) `User-Agent`

<details><summary>Answer</summary>

**(b) `Accept`:** `Content-Type` describes the format of the body being **sent**, e.g. `application/json`.
</details>

**126.** Which is **not** one of the REST architectural constraints?
- (a) Statelessness
- (b) Cacheability
- (c) Uniform interface
- (d) Mandatory XML payloads

<details><summary>Answer</summary>

**(d) Mandatory XML payloads:** REST does not mandate a format; JSON is most common. The others are client-server, layered system and (optionally) code on demand.
</details>

**127.** **HATEOAS** in REST means:
- (a) Responses include hyperlinks to related actions and resources, so clients navigate the API dynamically
- (b) All APIs must use HTTPS
- (c) Requests are encrypted
- (d) XML only

<details><summary>Answer</summary>

**(a) Responses include hyperlinks to related actions and resources, so clients navigate the API dynamically:** HATEOAS = Hypermedia As The Engine Of Application State, the highest level of the Richardson maturity model.
</details>

**128.** ⭐ **GraphQL** differs from REST in that:
- (a) It uses many endpoints, one per resource
- (b) It typically exposes a single endpoint, and clients specify exactly which fields they need
- (c) It cannot read data
- (d) It works only over UDP

<details><summary>Answer</summary>

**(b) It typically exposes a single endpoint, and clients specify exactly which fields they need:** It avoids REST's over-fetching and under-fetching. It was developed by Facebook.
</details>

**129.** A **webhook** is:
- (a) A browser plugin
- (b) An HTTP callback: a server sends a POST to your URL when an event occurs (push instead of polling)
- (c) A type of malware
- (d) A CSS selector

<details><summary>Answer</summary>

**(b) An HTTP callback: a server sends a POST to your URL when an event occurs (push instead of polling):** Payment gateways use webhooks to notify merchants of successful payments.
</details>

**130.** ⭐ **WebSocket** provides:
- (a) One-way server-to-client messages only
- (b) A persistent, full-duplex connection over a single TCP connection, upgraded from HTTP
- (c) Email delivery
- (d) File transfer over UDP

<details><summary>Answer</summary>

**(b) A persistent, full-duplex connection over a single TCP connection, upgraded from HTTP:** URLs start with `ws://` or `wss://`. It suits chat, live stock tickers and dashboards.
</details>

**131.** ⭐ **HTTP/2** improves on HTTP/1.1 mainly through:
- (a) Plain-text headers
- (b) Binary framing, multiplexing many requests over one connection, and header compression
- (c) Removing TLS
- (d) Using UDP

<details><summary>Answer</summary>

**(b) Binary framing, multiplexing many requests over one connection, and header compression:** HTTP/3 runs over **QUIC** (on UDP) to avoid TCP head-of-line blocking.
</details>

**132.** `Cache-Control: no-store` tells caches to:
- (a) Cache for one day
- (b) Never store the response (for sensitive data such as banking pages)
- (c) Store but revalidate
- (d) Compress the response

<details><summary>Answer</summary>

**(b) Never store the response (for sensitive data such as banking pages):** `no-cache` allows storing but requires revalidation before each use, a common source of confusion.
</details>

**133.** In HTTP/1.1, **persistent (keep-alive)** connections:
- (a) Are disabled by default
- (b) Are the default: several requests reuse one TCP connection
- (c) Require WebSocket
- (d) Exist only in HTTP/1.0

<details><summary>Answer</summary>

**(b) Are the default: several requests reuse one TCP connection:** Reusing the connection saves repeated TCP and TLS handshakes.
</details>

## B6. Server-side Programming, State and Authentication

**134.** ⭐ PHP code is executed on the:
- (a) Client's browser
- (b) Web server, which sends the generated HTML to the browser
- (c) DNS server
- (d) Database only

<details><summary>Answer</summary>

**(b) Web server, which sends the generated HTML to the browser:** Visitors see only the output, not the PHP source. PHP variables start with `$`.
</details>

**135.** In PHP, form data sent with the POST method is read from:
- (a) `$_GET`
- (b) `$_POST`
- (c) `$_COOKIE`
- (d) `$_FILES` only

<details><summary>Answer</summary>

**(b) `$_POST`:** Other superglobals: `$_REQUEST`, `$_SESSION`, `$_SERVER`, `$_FILES` (uploads).
</details>

**136.** **CGI (Common Gateway Interface)** is:
- (a) A graphics format
- (b) An early standard by which a web server runs external programs to generate dynamic content
- (c) A CSS framework
- (d) A database driver

<details><summary>Answer</summary>

**(b) An early standard by which a web server runs external programs to generate dynamic content:** It was later replaced by faster models: FastCGI, servlets and app-server modules.
</details>

**137.** ⭐ Laravel, Django and Spring are web frameworks for, respectively:
- (a) Python, PHP, Java
- (b) PHP, Python, Java
- (c) Java, PHP, Python
- (d) PHP, Java, Python

<details><summary>Answer</summary>

**(b) PHP, Python, Java:** Ruby on Rails = Ruby; ASP.NET = C#/.NET; Express = Node.js.
</details>

**138.** An **ORM** (e.g. Hibernate, Django ORM, Entity Framework):
- (a) Optimises network routes
- (b) Maps program objects to relational database tables
- (c) Is a type of web server
- (d) Encrypts sessions

<details><summary>Answer</summary>

**(b) Maps program objects to relational database tables:** It reduces hand-written SQL and, with parameter binding, helps prevent SQL injection.
</details>

**139.** The **session ID** of a server-side session is most commonly kept on the client in a:
- (a) URL path always
- (b) Cookie
- (c) Hidden HTML comment
- (d) DNS record

<details><summary>Answer</summary>

**(b) Cookie:** Protect it with the `HttpOnly`, `Secure` and `SameSite` attributes. Putting it in URLs leaks it through logs and Referer headers.
</details>

**140.** ⭐ The cookie attribute `SameSite=Strict` (or `Lax`) mainly defends against:
- (a) SQL injection
- (b) CSRF
- (c) DDoS
- (d) Buffer overflow

<details><summary>Answer</summary>

**(b) CSRF:** The browser does not send the cookie on cross-site requests, so a forged form on another site arrives unauthenticated.
</details>

**141.** HTTP **Basic** authentication sends credentials:
- (a) Hashed with SHA-256
- (b) Base64-encoded in the Authorization header, which is not encryption, so HTTPS is required
- (c) Inside a cookie only
- (d) Through a WebSocket

<details><summary>Answer</summary>

**(b) Base64-encoded in the Authorization header, which is not encryption, so HTTPS is required:** Base64 is decoded trivially; only TLS protects it in transit.
</details>

**142.** **OpenID Connect** adds to OAuth 2.0:
- (a) Payment processing
- (b) An identity layer: an ID token (a JWT) that tells the app **who** the user is
- (c) File storage
- (d) Email delivery

<details><summary>Answer</summary>

**(b) An identity layer: an ID token (a JWT) that tells the app **who** the user is:** OAuth 2.0 alone handles authorisation (delegated access), not authentication. "Sign in with Google" uses OIDC.
</details>

**143.** A **Single Page Application (SPA)**:
- (a) Has only one HTML element
- (b) Loads one HTML page and updates content dynamically with JavaScript, without full page reloads
- (c) Cannot call APIs
- (d) Is always server-rendered

<details><summary>Answer</summary>

**(b) Loads one HTML page and updates content dynamically with JavaScript, without full page reloads:** Examples: Gmail and React or Angular apps. Server-side rendering (SSR) improves first load time and SEO.
</details>

**144.** A **Progressive Web App (PWA)** typically uses ______ to work offline.
- (a) Cookies
- (b) Service workers with a cache
- (c) Flash
- (d) iframes

<details><summary>Answer</summary>

**(b) Service workers with a cache:** A PWA is also installable through a web app manifest and requires HTTPS.
</details>

**145.** ⭐ The **LAMP** stack consists of:
- (a) Linux, Apache, MySQL, PHP/Perl/Python
- (b) Laravel, Angular, MongoDB, Python
- (c) Linux, AWS, MariaDB, Perl
- (d) Lua, Apache, Mongo, PHP

<details><summary>Answer</summary>

**(a) Linux, Apache, MySQL, PHP/Perl/Python:** MEAN = MongoDB, Express, Angular, Node.js; MERN replaces Angular with React.
</details>

**146.** WordPress, Drupal and Joomla are:
- (a) Web browsers
- (b) Content Management Systems (CMS)
- (c) Databases
- (d) Programming languages

<details><summary>Answer</summary>

**(b) Content Management Systems (CMS):** WordPress (written in PHP) powers over 40% of websites.
</details>

**147.** The standard for web **accessibility** (e.g. for screen-reader users) is:
- (a) WCAG
- (b) PCI DSS
- (c) ISO 27001
- (d) OWASP

<details><summary>Answer</summary>

**(a) WCAG:** WCAG = Web Content Accessibility Guidelines from the W3C. Its four principles are POUR: Perceivable, Operable, Understandable, Robust.
</details>

**148.** The maximum size of a single cookie in most browsers is about:
- (a) 4 KB
- (b) 1 MB
- (c) 5 MB
- (d) 64 bytes

<details><summary>Answer</summary>

**(a) 4 KB:** `localStorage` offers about 5–10 MB per origin and is never sent to the server automatically.
</details>

## B7. Previous-Exam Questions

Questions from the **BB AD (ICT) 2025** and **49th BCS Computer Science (2025)** papers. Already in this bank: HTTP 500 vs 502 vs 504 (Q119).

**149.** ⭐ 📜 Which is **not** a web server? *(BB AD ICT 2025)*
- (a) Apache Tomcat
- (b) PHP
- (c) Jetty
- (d) Tornado

<details><summary>Answer</summary>

**(b) PHP:** PHP is a server-side scripting language run by a web server. Tomcat and Jetty are Java servers; Tornado is a Python web server.
</details>

**150.** ⭐ 📜 HTTP status code **500** means: *(BB AD ICT 2025)*
- (a) Bad Request
- (b) Unauthorized
- (c) Internal Server Error
- (d) Not Found

<details><summary>Answer</summary>

**(c) Internal Server Error:** 5xx = server error; 500 is a generic unhandled server failure. 400 = Bad Request, 401 = Unauthorized, 404 = Not Found.
</details>

**151.** 📜 ______ is used to store web pages and addresses for faster future use. *(49th BCS CS 2025)*
- (a) Routing
- (b) DNS resolution
- (c) Caching
- (d) ARP resolution

<details><summary>Answer</summary>

**(c) Caching:** Caching keeps copies of fetched content (and DNS answers) so later requests are served faster.
</details>

**152.** ⭐ 📜 Which protocol is used together with HTTP in HTTPS? *(49th BCS CS 2025)*
- (a) SHA
- (b) SSH
- (c) TLS
- (d) VPN

<details><summary>Answer</summary>

**(c) TLS:** HTTPS = HTTP over TLS (formerly SSL), on port 443.
</details>
