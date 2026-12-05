# 🕸️ Client-Server, Web Programming and Internet: Detailed Notes for Bangladesh Bank AD (ICT)

> **Priority:** Rank **10 of 12** · 🟠 **P2** · about **4–5 of 70** Preliminary MCQs, plus client-server architecture, HTTP, REST and web-security questions in the 150-mark written paper.\
> **Syllabus sub-topics:** Internet history, governance and Bangladesh milestones · Client-server and n-tier architecture · HTTP/HTTPS: methods, status codes, headers, versions · Cookies, sessions and web authentication · HTML5 · CSS · JavaScript, DOM and AJAX · Server-side programming and frameworks · Web services: REST, SOAP, JSON, XML · Web performance, accessibility and SEO.\
> **Practice after reading:** `Preliminary/ICT/06 - Client-Server, Web Programming and Internet/Web_MCQ` · **Written model answers:** `Written/ICT/13 - Web Technology and Internet/Web_Written`\
> **Priority key:** 🔴 P1 = must know, asked almost every year · 🟠 P2 = know well · 🟢 P3 = read once. **📝** marks a point that is often asked as an MCQ. **JavaScript outputs below were checked by running them in Node.js.**

---

## 📑 Contents

1. 🟢 The Internet: history, governance and Bangladesh
2. 🔴 Client-server architecture
3. 🔴 HTTP and HTTPS
4. 🟠 State management and web authentication
5. 🟠 HTML and HTML5
6. 🟠 CSS
7. 🟠 JavaScript
8. 🟠 Server-side programming and web application stacks
9. 🟠 Web services and APIs: REST, SOAP, JSON, XML
10. 🟢 Web security essentials
11. 🟢 Performance, SEO, accessibility and other web terms
12. ⚠️ Exam traps and quick revision

---

## 🟢 1. The Internet: history, governance and Bangladesh

### 1.1 Internet vs World Wide Web

| Internet | World Wide Web (WWW) |
|---|---|
| A global **network of networks** (infrastructure) | A **service** that runs on the Internet: linked hypertext documents |
| Uses TCP/IP | Uses **HTTP/HTTPS, HTML, URLs** |
| Began with ARPANET, 1969 | Invented by **Tim Berners-Lee** at **CERN**, proposed **1989**, public 1991 |
| Carries many services: web, email, FTP, VoIP, streaming | Is one of those services |

📝 **Email and FTP are Internet services that are not part of the Web.**

### 1.2 History timeline

| Year | Event |
|---|---|
| **1969** | **ARPANET** (US Department of Defense's ARPA) connects 4 nodes (UCLA, Stanford Research Institute, UCSB, University of Utah) |
| 1971 | First network email (Ray Tomlinson; introduced the **@** sign) |
| 1974 | Vint Cerf and Bob Kahn publish TCP/IP ("fathers of the Internet") |
| **1 January 1983** | ARPANET switches to **TCP/IP**; DNS introduced in 1983–84 |
| **1989–91** | Tim Berners-Lee invents the **WWW**: **HTML, HTTP, URL** and the first browser/editor (WorldWideWeb) and web server (CERN httpd) |
| 1993 | **Mosaic**, the first popular graphical browser (NCSA); CERN puts the Web in the public domain |
| 1994 | Netscape Navigator; **W3C** founded by Berners-Lee |
| 1995 | Internet Explorer, JavaScript (Brendan Eich, Netscape), Amazon, eBay |
| 1998 | Google founded; ICANN created |
| 2004–08 | "Web 2.0" (Facebook 2004, YouTube 2005), Chrome (2008) |
| 2014 | HTML5 becomes a W3C Recommendation |

### 1.3 Who runs the Internet

| Organisation | Role |
|---|---|
| **ICANN** (Internet Corporation for Assigned Names and Numbers) | Coordinates **domain names and IP addresses** globally |
| **IANA** (Internet Assigned Numbers Authority, under ICANN) | Root zone, IP address blocks, protocol numbers and **port numbers** |
| **RIRs** (Regional Internet Registries) | Allocate IP addresses by region; **APNIC** serves Asia-Pacific (including Bangladesh) |
| **IETF** (Internet Engineering Task Force) | Develops Internet standards published as **RFCs** (Request for Comments) |
| **W3C** (World Wide Web Consortium) | Web standards: HTML, CSS, XML, accessibility (WCAG) |
| WHATWG | Maintains the HTML "Living Standard" with browser vendors |
| ISOC (Internet Society) | Policy and support for the IETF |
| ITU | UN agency for telecommunications standards |

### 1.4 Domain names

```
   https://www.bb.org.bd/
               |  |   |
               |  |   +-- ccTLD (.bd = Bangladesh)
               |  +------ second-level domain (.org.bd)
               +--------- domain of Bangladesh Bank; "www" is a host/subdomain
```

| TLD type | Examples |
|---|---|
| **gTLD** (generic) | .com, .org, .net, .edu, .gov, .info, new gTLDs (.bank, .app) |
| **ccTLD** (country code, 2 letters) | **.bd** (Bangladesh), .in, .uk, .us |
| IDN ccTLD (non-Latin script) | **.বাংলা** (Bangla script ccTLD for Bangladesh) |
| sTLD (sponsored) | .museum, .aero |

📝 The **.bd** and **.বাংলা** ccTLDs are administered by **BTCL** (Bangladesh Telecommunications Company Limited). DNS resolution is covered in `01_Networking_Notes` §8.1.

### 1.5 Internet structure

- **ISP (Internet Service Provider)** tiers: **Tier 1** (global backbones that exchange traffic freely: settlement-free peering), Tier 2 (regional, buy transit and peer), Tier 3 (local access ISPs).
- **IXP (Internet Exchange Point):** where networks exchange local traffic directly instead of through international links (Bangladesh: **BDIX** and other licensed IXPs), cutting cost and latency.
- **IIG (International Internet Gateway)** operators connect Bangladesh's ISPs to international bandwidth; **ITC** (International Terrestrial Cable) operators bring bandwidth over land links.
- **Submarine cables** carry most international traffic.

### 1.6 Bangladesh Internet milestones

| Year | Milestone |
|---|---|
| Early 1990s | Offline email (UUCP/BBS) services |
| **June 1996** | **Online Internet** service begins via **VSAT** (satellite) |
| **2006** | First submarine cable, **SEA-ME-WE 4**, landing at **Cox's Bazar** |
| **2017** | Second submarine cable, **SEA-ME-WE 5**, landing at **Kuakata** |
| | Submarine cables are operated by **BSCPLC** (Bangladesh Submarine Cables PLC) |
| 2018 | **Bangabandhu Satellite-1** launched (Bangladesh's first communication satellite) |
| 2013 / 2018 / 2021 | 3G / 4G / 5G (trial) mobile services launched |

(Regulator: **BTRC**, Bangladesh Telecommunication Regulatory Commission.)

### 1.7 Web generations and network types

| Generation | Description |
|---|---|
| **Web 1.0** | **Read-only**, static pages; few creators, many readers |
| **Web 2.0** | **Read-write**, interactive, user-generated content, social media, AJAX |
| **Web 3.0** | Two meanings: the **Semantic Web** (machine-readable meaning: RDF, ontologies; Berners-Lee) and the **decentralised web** built on blockchain ("Web3") |

- **Intranet:** a private network using Internet technology **inside an organisation** (a bank's staff portal).
- **Extranet:** an intranet partly opened to **authorised outsiders** (partners, suppliers, correspondent banks).
- **Darknet / dark web:** overlay networks needing special software (Tor) for access; deep web = pages not indexed by search engines (online banking pages are part of the deep web).

### 1.8 URL, URI and URN

```
  https://www.bb.org.bd:443/en/pub/index.php?lang=en&page=2#rates
  \___/   \___________/ \_/\_______________/ \______________/ \___/
  scheme       host      port     path         query string   fragment
```

| Part | Meaning |
|---|---|
| **Scheme** (protocol) | `http`, `https`, `ftp`, `mailto` |
| **Host** | Domain name (subdomain + domain + TLD) or IP address |
| **Port** | Optional; default 80 for HTTP, **443** for HTTPS |
| **Path** | Location of the resource on the server |
| **Query string** | After `?`: key=value pairs separated by `&` |
| **Fragment** | After `#`: a part **within** the page; **not sent to the server** |

- **URI** (Uniform Resource Identifier) = any identifier of a resource. **URL** (Locator) = a URI that says **where** it is (how to get it). **URN** (Name) = a URI that **names** it persistently (`urn:isbn:9780131103627`). Every URL is a URI.
- **URL encoding:** special characters are written as `%XX` (space = `%20` or `+` in query strings).
- **Absolute URL** (full address) vs **relative URL** (relative to the current page: `../images/logo.png`).

---

## 🔴 2. Client-server architecture

### 2.1 Client-server model

```
   +--------+    request (HTTP GET /balance)     +--------+
   | Client | ---------------------------------> | Server |
   |(browser|                                    |(web/app|
   |  app)  | <--------------------------------- | server)|
   +--------+    response (200 OK + data)        +--------+
```

- **Client:** requests services; initiates communication (browser, mobile app, ATM).
- **Server:** provides services; waits for requests, serves many clients (web server, database server, mail server).
- **Advantages:** centralised data and security, easier backup and administration, scalable servers, clients can be thin.
- **Disadvantages:** server is a single point of failure and a bottleneck (needs redundancy and load balancing); server costs.

| Basis | Client-server | Peer-to-peer (P2P) |
|---|---|---|
| Roles | Fixed: clients and dedicated servers | Every node is **both** client and server |
| Control | Centralised | Decentralised |
| Security | Easier to secure | Harder |
| Scalability | Limited by server capacity | Grows as peers join |
| Cost | Server hardware/software | Cheap |
| Examples | Online banking, email, web | BitTorrent, blockchain networks, Skype (early) |

### 2.2 Tiered architectures

| Architecture | Layers | Example |
|---|---|---|
| **1-tier** | Everything on one machine | A desktop app with a local database |
| **2-tier** | **Client** (UI + some logic) ↔ **database server** | Old branch software connecting directly to the DB |
| **3-tier** | **Presentation** (browser/app) → **Application/business logic** (app server) → **Data** (database server) | **Internet banking** |
| **n-tier** | More layers: web server, API gateway, application services, cache, database | Modern digital banking |

```
   Presentation tier          Application (logic) tier          Data tier
   +----------------+   HTTP  +-----------------------+   SQL   +------------+
   | Browser / app  | ------> | Web/app server        | ------> | Database   |
   | (HTML, CSS, JS)| <------ | (Java, .NET, PHP,     | <------ | (Oracle,   |
   +----------------+         |  Node.js)             |         |  MySQL)    |
                              +-----------------------+         +------------+
```

**Why 3-tier is better than 2-tier:** business logic is centralised (easier to change), the database is **not directly exposed** to clients (security), each tier can be **scaled** separately, and clients can be thin.

### 2.3 Thin vs thick client

| Thin client | Thick (fat) client |
|---|---|
| Most processing on the **server** | Most processing on the **client** |
| Light client (browser, terminal) | Needs more client resources |
| Easy to update (change the server) | Updates must be installed on every client |
| Needs the network | Can work partly offline |
| Web applications, VDI | Desktop software, games |

### 2.4 Web server vs application server

| Web server | Application server |
|---|---|
| Serves **HTTP** requests, mostly **static content** (HTML, images, CSS, JS) | Runs **business logic** and generates **dynamic content**; manages transactions, connection pooling, security |
| **Apache HTTP Server, Nginx, Microsoft IIS**, LiteSpeed | **Apache Tomcat** (servlet container), JBoss/WildFly, WebLogic, WebSphere, GlassFish |

📝 Nginx is often used as a **reverse proxy** and load balancer in front of application servers.

### 2.5 Stateful vs stateless

- **Stateless:** the server keeps **no memory** of previous requests; each request carries all needed information. **HTTP is stateless.** Easier to scale (any server can handle any request).
- **Stateful:** the server remembers client state between requests (FTP sessions, database connections, TCP).

### 2.6 Scaling and supporting components

- **Load balancer:** distributes requests across several servers (round robin, least connections, IP hash); provides **high availability**. Layer 4 (TCP) or Layer 7 (HTTP). **Sticky sessions** send a user to the same server.
- **Forward proxy:** acts for **clients** (content filtering, caching, hiding client IPs). **Reverse proxy:** acts for **servers** (load balancing, TLS termination, caching, WAF).
- **CDN (Content Delivery Network):** copies static content to **edge servers near users** → faster loading, less load on the origin, protection against DDoS (Cloudflare, Akamai, CloudFront).
- **Caching:** browser cache, proxy cache, CDN, server-side cache (**Redis**, Memcached), database query cache.
- **Vertical scaling** (bigger server) vs **horizontal scaling** (more servers): see `12_Cloud_Notes`.

---

## 🔴 3. HTTP and HTTPS

### 3.1 HTTP basics

**HTTP (HyperText Transfer Protocol)** is an **application-layer, request-response, stateless** protocol, normally over **TCP port 80**. **HTTPS** is HTTP over **TLS**, port **443** (TLS details: `06_Security_Notes` §6.6).

**HTTP request:**
```
POST /api/transfer HTTP/1.1                 <- request line: method, path, version
Host: ibanking.examplebank.com.bd           <- headers
Content-Type: application/json
Authorization: Bearer eyJhbGciOi...
Cookie: SESSIONID=abc123

{"to": "0123456789", "amount": 5000}        <- body (after a blank line)
```

**HTTP response:**
```
HTTP/1.1 201 Created                         <- status line: version, status code, reason phrase
Content-Type: application/json
Set-Cookie: SESSIONID=abc123; HttpOnly; Secure; SameSite=Strict
Cache-Control: no-store

{"status": "success", "ref": "TXN20261205001"}
```

### 3.2 HTTP methods

| Method | Purpose | Body? | **Safe** | **Idempotent** | Cacheable |
|---|---|---|---|---|---|
| **GET** | **Retrieve** a resource | No | ✅ | ✅ | ✅ |
| **POST** | **Create** a resource / submit data | Yes | ❌ | ❌ | Rarely |
| **PUT** | **Replace** a resource entirely (or create at a known URL) | Yes | ❌ | ✅ | ❌ |
| **PATCH** | **Partially update** a resource | Yes | ❌ | ❌ (not guaranteed) | ❌ |
| **DELETE** | **Remove** a resource | Optional | ❌ | ✅ | ❌ |
| **HEAD** | Like GET but returns **headers only** | No | ✅ | ✅ | ✅ |
| **OPTIONS** | Ask which methods are allowed (used in **CORS preflight**) | No | ✅ | ✅ | ❌ |
| TRACE | Echo the request (diagnostics; usually disabled for security) | No | ✅ | ✅ | ❌ |
| CONNECT | Create a tunnel (HTTPS through a proxy) | | ❌ | ❌ | ❌ |

- **Safe:** does not change server state (read-only).
- **Idempotent:** making the **same request many times** has the **same effect as once** (DELETE /account/5 twice still leaves it deleted; POST /transfer twice makes **two** transfers).

| GET | POST |
|---|---|
| Data in the **URL query string** (visible, bookmarkable, stored in history and logs) | Data in the **request body** |
| Length limited by URL limits | No practical limit |
| Cacheable | Not cached by default |
| Only ASCII in the URL (encoded) | Any data, including files (multipart/form-data) |
| **Never use for passwords or sensitive data** | Used for forms, logins, transactions |
| Safe and idempotent | Neither |

### 3.3 HTTP status codes

| Class | Meaning |
|---|---|
| **1xx** | Informational (100 Continue, 101 Switching Protocols for WebSocket) |
| **2xx** | **Success** |
| **3xx** | **Redirection** |
| **4xx** | **Client error** |
| **5xx** | **Server error** |

| Code | Name | Meaning / when used |
|---|---|---|
| **200** | **OK** | Request succeeded |
| **201** | **Created** | New resource created (after POST/PUT) |
| 202 | Accepted | Accepted for processing, not finished (asynchronous jobs) |
| **204** | No Content | Success with no body (often after DELETE) |
| **301** | **Moved Permanently** | Resource has a new permanent URL (search engines update links) |
| **302** | **Found** | **Temporary** redirect |
| 303 | See Other | Redirect to another URL with GET (after a POST form) |
| **304** | **Not Modified** | Cached copy is still valid (conditional GET) |
| 307 / 308 | Temporary / Permanent Redirect | Like 302/301 but the **method must not change** |
| **400** | **Bad Request** | Malformed request or invalid data |
| **401** | **Unauthorized** | **Not authenticated**: credentials missing or wrong |
| 402 | Payment Required | Reserved |
| **403** | **Forbidden** | **Authenticated but not allowed** (no permission) |
| **404** | **Not Found** | Resource does not exist |
| **405** | Method Not Allowed | e.g. DELETE on a read-only resource |
| 408 | Request Timeout | Client took too long |
| 409 | Conflict | Conflicts with the current state (duplicate, version conflict) |
| 410 | Gone | Permanently removed |
| 413 | Payload Too Large | Upload too big |
| 415 | Unsupported Media Type | Wrong Content-Type |
| 418 | I'm a teapot | April Fools' joke (RFC 2324) |
| **429** | **Too Many Requests** | **Rate limit** exceeded |
| **500** | **Internal Server Error** | Generic server failure (unhandled exception) |
| 501 | Not Implemented | Method not supported by the server |
| **502** | **Bad Gateway** | A gateway/proxy got an **invalid response** from the upstream server |
| **503** | **Service Unavailable** | Server overloaded or down for **maintenance** |
| **504** | **Gateway Timeout** | The upstream server **did not respond in time** |

📝 **401 vs 403:** 401 = "who are you?" (log in); 403 = "I know who you are, but you may not" (no permission).\
📝 **301 vs 302:** permanent vs temporary redirect. **404** = not found; **410** = gone forever.

### 3.4 Important headers

| Header | Direction | Purpose |
|---|---|---|
| `Host` | Request | Target domain (**mandatory in HTTP/1.1**; allows virtual hosting of many sites on one IP) |
| `User-Agent` | Request | Browser/client identification |
| `Accept`, `Accept-Language`, `Accept-Encoding` | Request | Content negotiation (formats, language, gzip) |
| `Authorization` | Request | Credentials (`Basic …`, `Bearer <token>`) |
| `Cookie` / `Set-Cookie` | Request / response | Send / set cookies |
| `Content-Type` | Both | Media (MIME) type of the body: `text/html`, `application/json`, `multipart/form-data` |
| `Content-Length` | Both | Body size in bytes |
| `Location` | Response | Target of a redirect (3xx) or a created resource (201) |
| `Cache-Control`, `Expires`, `ETag`, `Last-Modified` | Response | Caching rules and validators |
| `If-None-Match`, `If-Modified-Since` | Request | Conditional GET (may return **304**) |
| `Referer` | Request | Page that linked to this request (misspelt in the standard) |
| `Origin` | Request | Origin of a cross-site request (CORS) |
| `Access-Control-Allow-Origin` | Response | **CORS**: which origins may read the response |
| `Strict-Transport-Security` | Response | **HSTS**: force HTTPS |
| `Content-Security-Policy` | Response | **CSP**: limit script sources (stops XSS) |
| `X-Frame-Options` | Response | Stop clickjacking (no framing) |

**MIME types:** `text/html`, `text/css`, `application/javascript`, `application/json`, `application/xml`, `image/png`, `application/pdf`.

### 3.5 HTTP versions

| Version | Year | Key features |
|---|---|---|
| HTTP/0.9 | 1991 | GET only, HTML only |
| HTTP/1.0 | 1996 | Headers, status codes, methods; **new TCP connection per request** |
| **HTTP/1.1** | 1997 | **Persistent connections (keep-alive)** by default, **pipelining**, **`Host` header** (virtual hosting), chunked transfer, better caching |
| **HTTP/2** | 2015 | **Binary** framing, **multiplexing** (many requests over one connection, no head-of-line blocking at HTTP level), **header compression (HPACK)**, server push, stream priorities |
| **HTTP/3** | 2022 | Runs over **QUIC (on UDP)** instead of TCP; built-in TLS 1.3; faster connection setup; no TCP head-of-line blocking; survives network changes (Wi-Fi ↔ 4G) |

### 3.6 Caching

- **`Cache-Control: max-age=3600`** (cache for an hour), `no-cache` (revalidate before using), **`no-store`** (never store: use for **banking pages** with sensitive data), `private` (only the browser may cache), `public`.
- **ETag** (a version fingerprint) and **Last-Modified** let the browser ask "has it changed?"; the server replies **304 Not Modified** if not.

### 3.7 Same-origin policy and CORS

- **Same-origin policy (SOP):** a page's scripts can read responses only from the **same origin** = same **scheme + host + port**. `https://bb.org.bd` and `http://bb.org.bd` are **different** origins (different scheme).
- **CORS (Cross-Origin Resource Sharing):** a server can **relax** the SOP with headers like `Access-Control-Allow-Origin: https://app.example.com`. For non-simple requests, the browser first sends a **preflight OPTIONS** request.
- 📝 CORS is enforced by **browsers**; it does not protect a server from non-browser clients.

---

## 🟠 4. State management and web authentication

### 4.1 Client-side and server-side state

Because HTTP is stateless, applications keep state with:

| Basis | **Cookie** | **Session** | **localStorage** | **sessionStorage** |
|---|---|---|---|---|
| Stored at | **Browser** | **Server** (only a session ID in a cookie) | Browser | Browser |
| Capacity | **~4 KB** per cookie | Server-limited | **~5–10 MB** | ~5 MB |
| Sent with every request | **Yes** (automatically) | Only the ID cookie | **No** | No |
| Lifetime | Until `Expires`/`Max-Age` (or browser close for session cookies) | Until logout or timeout | **Until cleared** | **Until the tab is closed** |
| Accessible by JavaScript | Yes, unless **HttpOnly** | No (data on the server) | Yes | Yes |
| Security | Can be stolen by XSS (without HttpOnly) or abused by CSRF | **More secure** (data stays on server) | Readable by any script on the page (XSS risk); **never store tokens of high value** | Same |

Other techniques: hidden form fields, URL rewriting (session ID in the URL: **insecure**), tokens (JWT).

**Cookie attributes:**

| Attribute | Effect |
|---|---|
| `Expires` / `Max-Age` | Persistent cookie lifetime (otherwise a **session cookie**, deleted when the browser closes) |
| `Domain`, `Path` | Where the cookie is sent |
| **`Secure`** | Sent **only over HTTPS** |
| **`HttpOnly`** | **JavaScript cannot read it** → protects session cookies from **XSS** theft |
| **`SameSite`** (`Strict`, `Lax`, `None`) | Controls sending on cross-site requests → protects against **CSRF** |

- **First-party cookies** (set by the site you visit) vs **third-party cookies** (set by other domains, e.g. ad trackers; being phased out by browsers).

### 4.2 Session-based vs token-based authentication

| Session-based | Token-based (JWT) |
|---|---|
| Server creates a **session** and stores state; browser holds a **session ID cookie** | Server issues a **signed token**; the client sends it (usually `Authorization: Bearer <token>`) |
| **Stateful** server (session store; sticky sessions or a shared store like Redis) | **Stateless** server: the token is self-contained |
| Easy to **revoke** (delete the session) | Hard to revoke before expiry (use short lifetimes + refresh tokens) |
| Best for traditional web apps | Best for APIs, mobile apps, microservices, SSO |

### 4.3 JWT (JSON Web Token)

Format: **`header.payload.signature`**, each part **Base64URL-encoded**.
- **Header:** algorithm and type (`{"alg": "HS256", "typ": "JWT"}`).
- **Payload:** **claims** such as `sub` (subject/user), `iat` (issued at), **`exp` (expiry)**, roles.
- **Signature:** HMAC or RSA/ECDSA signature over header + payload → proves **integrity** and authenticity.

📝 A standard JWT is **signed, not encrypted**: **anyone can decode and read the payload**. Never put passwords or secrets in it. (JWE is the encrypted variant.) Always validate the signature, `exp` and issuer; reject `alg: none`.

### 4.4 OAuth 2.0, OpenID Connect, SAML and SSO

- **OAuth 2.0** is an **authorisation** framework for **delegated access**: a user lets an application access their resources on another service **without giving it their password** (e.g. letting a budgeting app read account data through an open-banking API).
  - **Roles:** **resource owner** (user), **client** (the app), **authorisation server** (issues tokens), **resource server** (API).
  - **Tokens:** **access token** (short-lived) and **refresh token** (gets new access tokens).
  - **Grant types:** **authorisation code (with PKCE)** (web and mobile apps: recommended), **client credentials** (machine-to-machine), device code; the implicit and password grants are deprecated.
- **OpenID Connect (OIDC):** an **authentication** (identity) layer on top of OAuth 2.0; adds an **ID token** (a JWT) describing the user. "**Sign in with Google**" uses OIDC.
- **SAML 2.0:** XML-based standard for **enterprise SSO** between an identity provider (IdP) and service providers (SP).
- **SSO (Single Sign-On):** log in once to access many applications.
- **Other methods:** HTTP **Basic** authentication (Base64 username:password: only safe over HTTPS), API keys, mutual TLS (client certificates), **MFA** (see `06_Security_Notes`).

📝 **OAuth = authorisation (what the app may access); OIDC = authentication (who the user is).**

---

## 🟠 5. HTML and HTML5

### 5.1 Basics

**HTML (HyperText Markup Language)** describes the **structure and content** of web pages using **elements** (tags). It is a **markup language, not a programming language**. HTML5 is the current version (maintained as the WHATWG Living Standard).

```html
<!DOCTYPE html>                       <!-- tells the browser: HTML5 standards mode -->
<html lang="en">
<head>
    <meta charset="UTF-8">
    <!-- viewport meta: makes the page responsive on phones -->
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Bangladesh Bank</title>     <!-- shown in the browser tab -->
    <link rel="stylesheet" href="style.css">
</head>
<body>
    <h1>Exchange Rates</h1>
    <p>Rates as of <strong>today</strong>.</p>
    <a href="https://www.bb.org.bd" target="_blank">Visit BB</a>
    <img src="logo.png" alt="Bangladesh Bank logo">
    <script src="app.js"></script>
</body>
</html>
```

- **Element** = start tag + content + end tag: `<p>Hello</p>`. **Attributes** give extra information: `<a href="…">`.
- **Void (empty) elements** have **no closing tag**: `<br>`, `<hr>`, `<img>`, `<input>`, `<meta>`, `<link>`.
- HTML is **not case-sensitive** (lowercase is recommended). Comments: `<!-- … -->`.
- **Global attributes:** `id` (unique), `class` (shared styling), `style`, `title`, `hidden`, `data-*` (custom data), `lang`.

### 5.2 Common elements

| Purpose | Elements |
|---|---|
| Headings | `<h1>` (most important) … `<h6>` (least) |
| Text | `<p>`, `<br>` (line break), `<hr>` (thematic break), `<strong>` (importance, bold), `<em>` (emphasis, italic), `<b>`, `<i>`, `<u>`, `<mark>`, `<sub>`, `<sup>`, `<blockquote>`, `<pre>`, `<code>` |
| Links | `<a href="url">`; `target="_blank"` opens a new tab; `href="#id"` jumps within the page; `mailto:` |
| Images | `<img src="…" alt="…" width height>`; **`alt`** is shown if the image fails and read by screen readers |
| Lists | `<ul>` (unordered/bullets), **`<ol>`** (ordered/numbered), `<li>` (item), `<dl>`, `<dt>`, `<dd>` (description list) |
| Tables | `<table>`, `<tr>` (row), **`<th>`** (header cell), **`<td>`** (data cell), `<thead>`, `<tbody>`, `<tfoot>`, `<caption>`; `colspan`, `rowspan` |
| Containers | **`<div>`** (block, generic) and **`<span>`** (inline, generic) |
| Embedding | `<iframe>` (another page), `<embed>`, `<object>` |

### 5.3 Block vs inline

| Block-level | Inline |
|---|---|
| Starts on a **new line**, takes the **full width** | Flows **within a line**, only as wide as its content |
| Width/height can be set | Width/height ignored (use `inline-block`) |
| `<div>`, `<p>`, `<h1>`–`<h6>`, `<ul>`, `<ol>`, `<li>`, `<table>`, `<form>`, `<section>`, `<header>` | `<span>`, `<a>`, `<img>`, `<strong>`, `<em>`, `<b>`, `<input>`, `<label>`, `<button>` |

### 5.4 Semantic HTML5 elements

**Semantic elements** describe their **meaning**, which helps accessibility, SEO and maintenance.

| Element | Meaning |
|---|---|
| `<header>` | Introductory content / page or section header |
| `<nav>` | Navigation links |
| `<main>` | The main content (one per page) |
| `<section>` | A thematic grouping of content |
| `<article>` | Self-contained content (news item, blog post) |
| `<aside>` | Side content (sidebar) |
| `<footer>` | Footer |
| `<figure>` / `<figcaption>` | Image/diagram with caption |
| `<time>`, `<mark>`, `<details>`/`<summary>`, `<dialog>` | Date/time, highlight, expandable section, dialog box |

**Removed/deprecated in HTML5:** `<font>`, `<center>`, `<frame>`/`<frameset>`, `<big>`, `<strike>`, `<applet>` (use CSS, `<iframe>`, `<object>` instead).

### 5.5 Forms

```html
<form action="/login" method="post">
    <label for="uid">User ID</label>
    <input type="text" id="uid" name="uid" required maxlength="20">
    <input type="password" name="pwd" required>
    <input type="email" name="mail" placeholder="you@example.com">
    <select name="branch"><option value="1">Motijheel</option></select>
    <textarea name="note" rows="3"></textarea>
    <input type="checkbox" name="remember"> Remember me
    <button type="submit">Log in</button>
</form>
```

- **`action`** = URL that receives the data; **`method`** = `get` (default) or `post`. Only fields with a **`name`** attribute are submitted.
- **HTML5 input types:** `email`, `url`, `tel`, `number`, `range`, `date`, `time`, `datetime-local`, `month`, `week`, `color`, `search`, `file`; also `text`, `password`, `checkbox`, `radio`, `hidden`, `submit`, `reset`.
- **Validation attributes:** `required`, `min`, `max`, `minlength`, `maxlength`, **`pattern`** (regex), `placeholder`, `autocomplete`, `readonly`, `disabled`.
- **Radio buttons** with the same `name` allow **one choice**; checkboxes allow **many**.
- `enctype="multipart/form-data"` is needed for **file uploads**.

📝 Client-side validation improves usability but is **not security**: always validate again on the server.

### 5.6 Multimedia and HTML5 APIs

- **`<audio>`**, **`<video>`** (with `controls`, `autoplay`, `loop`, `<source>`), **`<canvas>`** (draw graphics with JavaScript: **raster**), **`<svg>`** (**vector** graphics, scalable without quality loss).
- **HTML5 APIs:** **Web Storage** (localStorage, sessionStorage), **Geolocation**, **Web Workers** (background threads), **WebSocket**, Drag and Drop, History API, IndexedDB, Notifications, Service Workers (offline, PWAs).
- **`<meta>` tags:** `charset`, **`viewport`** (responsive design), `description` and `keywords` (SEO), `robots`.
- **Character entities:** `&lt;` (<), `&gt;` (>), `&amp;` (&), `&quot;` ("), `&nbsp;` (non-breaking space), `&copy;` (©).

### 5.7 Accessibility

**Web accessibility** means people with disabilities can use the site. Standard: **WCAG** (Web Content Accessibility Guidelines, W3C) with principles **POUR**: Perceivable, Operable, Understandable, Robust. Practices: `alt` text for images, `<label>` for every input, semantic elements, keyboard navigation, sufficient colour contrast, **ARIA** attributes (`role`, `aria-label`) where needed.

---

## 🟠 6. CSS

### 6.1 Basics

**CSS (Cascading Style Sheets)** controls the **presentation** (layout, colours, fonts) of HTML, separating style from content.

```css
selector {
    property: value;
}
h1 { color: #0b3d91; font-size: 2rem; }
```

| Way to add CSS | Example | Priority (same specificity) |
|---|---|---|
| **Inline** | `<p style="color:red">` | **Highest** |
| **Internal (embedded)** | `<style> p { color: red; } </style>` in `<head>` | Medium |
| **External** | `<link rel="stylesheet" href="style.css">` | Same level as internal: **the rule that appears later wins** |

**External** stylesheets are best: reusable across pages and cached by the browser.

### 6.2 Selectors

| Selector | Example | Selects |
|---|---|---|
| Universal | `*` | All elements |
| Type (element) | `p` | All `<p>` |
| **Class** | `.note` | Elements with `class="note"` (many allowed) |
| **ID** | `#header` | The element with `id="header"` (unique per page) |
| Attribute | `input[type="email"]` | Elements with that attribute value |
| Grouping | `h1, h2` | Both |
| **Descendant** | `div p` | `<p>` **anywhere inside** a `<div>` |
| **Child** | `div > p` | `<p>` that are **direct children** of a `<div>` |
| Adjacent sibling | `h1 + p` | The first `<p>` **immediately after** an `<h1>` |
| General sibling | `h1 ~ p` | All `<p>` siblings after an `<h1>` |
| **Pseudo-class** | `a:hover`, `:focus`, `:first-child`, `:nth-child(2n)`, `:visited` | Elements in a **state** or position |
| **Pseudo-element** | `p::first-line`, `::first-letter`, `::before`, `::after` | A **part** of an element |

### 6.3 Cascade, specificity and inheritance

When several rules apply, the browser decides by: **1. importance** (`!important`) → **2. specificity** → **3. source order** (later wins).

**Specificity (a, b, c, d):**

| Component | Weight |
|---|---|
| **Inline style** | **1, 0, 0, 0** |
| Each **ID** | 0, 1, 0, 0 |
| Each **class, attribute selector, pseudo-class** | 0, 0, 1, 0 |
| Each **element, pseudo-element** | 0, 0, 0, 1 |
| Universal `*`, combinators | 0 |

**Examples:** `p` → (0,0,0,1) · `.note` → (0,0,1,0) · `div p.note` → (0,0,1,2) · `#nav .item a:hover` → **(0,1,2,1)** · `#a #b` → (0,2,0,0).\
📝 One ID beats any number of classes; `!important` overrides normal rules (use sparingly).

**Inheritance:** some properties pass from parent to child (**text properties**: `color`, `font-family`, `font-size`, `line-height`, `text-align`); others do not (**box properties**: `margin`, `padding`, `border`, `width`, `background`).

### 6.4 Box model

```
   +--------------------------------------------+
   |                  margin                    |   (transparent, outside the border)
   |   +------------------------------------+   |
   |   |              border                |   |
   |   |   +----------------------------+   |   |
   |   |   |          padding           |   |   |   (inside the border, takes background)
   |   |   |   +--------------------+   |   |   |
   |   |   |   |      content       |   |   |   |
   |   |   |   +--------------------+   |   |   |
   |   |   +----------------------------+   |   |
   |   +------------------------------------+   |
   +--------------------------------------------+
```

**Example:** `width: 200px; padding: 10px; border: 5px solid; margin: 20px;`
- **`box-sizing: content-box`** (default): width applies to content only → rendered box width = 200 + 2 × 10 + 2 × 5 = **230 px**; space taken including margins = 230 + 40 = **270 px**.
- **`box-sizing: border-box`:** width **includes padding and border** → box width = **200 px**, content width = 200 − 20 − 10 = **170 px**.

📝 **Margin collapsing:** vertical margins of adjacent block elements combine into the **larger** one, not their sum.

### 6.5 Display and positioning

| `display` | Behaviour |
|---|---|
| `block` | New line, full width |
| `inline` | In line; width/height ignored |
| `inline-block` | In line but accepts width/height |
| **`none`** | **Removed** from layout (takes no space) |
| `flex` | Flexbox container |
| `grid` | Grid container |

📝 `display: none` removes the element and its space; **`visibility: hidden`** hides it but **keeps its space**.

| `position` | Positioned relative to | In normal flow? |
|---|---|---|
| **`static`** (default) | Normal flow (top/left ignored) | Yes |
| **`relative`** | **Its own normal position** | Yes (original space kept) |
| **`absolute`** | Nearest **positioned ancestor** (not static), else the page | **No** |
| **`fixed`** | The **viewport** (stays when scrolling) | No |
| **`sticky`** | Relative until a scroll threshold, then fixed | Yes |

- **`z-index`:** stacking order of positioned elements (higher = in front).
- **`float`** (older layout method) and `clear`.
- **`overflow`:** `visible`, `hidden`, `scroll`, `auto`.

### 6.6 Flexbox and Grid

| Flexbox | Grid |
|---|---|
| **One-dimensional** layout (a row **or** a column) | **Two-dimensional** layout (rows **and** columns) |
| Content-first: items size themselves | Layout-first: define the grid, place items |
| `display: flex; justify-content` (main axis); `align-items` (cross axis); `flex-direction`; `flex-wrap`; `gap` | `display: grid; grid-template-columns: 1fr 2fr; grid-template-rows; grid-area; gap` |
| Navigation bars, aligning items | Whole page layouts, dashboards |

`justify-content: center; align-items: center;` on a flex container centres its child both ways.

### 6.7 Units, colours and responsive design

| Unit | Relative to |
|---|---|
| `px` | Absolute (CSS pixel) |
| **`em`** | Font size of the **parent** (for `font-size`) or the element itself |
| **`rem`** | Font size of the **root** (`<html>`) element |
| `%` | Parent's dimension |
| `vw` / `vh` | 1% of the **viewport** width / height |
| `fr` | Fraction of free space in a grid |

**Colours:** names (`red`), hex (`#0b3d91`, `#fff`), `rgb(11, 61, 145)`, `rgba(…, 0.5)` (with opacity), `hsl()`.

**Responsive web design (RWD):** one site adapts to all screen sizes using a **fluid grid**, **flexible images** (`max-width: 100%`) and **media queries**:

```css
@media (max-width: 600px) {
    .sidebar { display: none; }
}
```

**Mobile-first** design writes the small-screen CSS first and adds wider layouts with `min-width` queries.

**CSS tools:** preprocessors **Sass/SCSS**, Less (variables, nesting, mixins); frameworks **Bootstrap** (12-column grid, components), **Tailwind CSS** (utility classes); CSS **variables** (`--brand: #0b3d91;`); **transitions** and **animations** (`@keyframes`).

---

## 🟠 7. JavaScript

### 7.1 Basics

**JavaScript (JS)** is a **high-level, interpreted (JIT-compiled), dynamically typed** language that makes web pages interactive. Created by **Brendan Eich at Netscape in 1995** (in about 10 days); standardised as **ECMAScript** (ES6 = ES2015 brought major features). Despite the name, it is **unrelated to Java**.

- Runs in the **browser** (client-side; engines: **V8** in Chrome/Edge, SpiderMonkey in Firefox, JavaScriptCore in Safari) and on the **server** with **Node.js** (V8-based, 2009).
- **Single-threaded** with an **event loop** for asynchronous work.

**Data types:** primitives **string, number, bigint, boolean, undefined, null, symbol**; and **object** (including arrays and functions).

### 7.2 var, let and const

| Basis | `var` | `let` | `const` |
|---|---|---|---|
| Scope | **Function** scope | **Block** scope | **Block** scope |
| Hoisting | Hoisted and initialised to **`undefined`** | Hoisted but in the **Temporal Dead Zone** (access before declaration → **ReferenceError**) | Same as `let` |
| Re-declare in the same scope | Allowed | ❌ | ❌ |
| Re-assign | ✅ | ✅ | ❌ (but object **contents** can still change) |

```js
console.log(typeof hoisted); var hoisted = 5;   // undefined
console.log(tdz); let tdz = 1;                  // ReferenceError

for (var i = 0; i < 3; i++) setTimeout(() => console.log(i), 0);   // 3 3 3 (one shared i)
for (let j = 0; j < 3; j++) setTimeout(() => console.log(j), 0);   // 0 1 2 (new j each iteration)
```

### 7.3 Type coercion and comparison (all verified)

| Expression | Result | Why |
|---|---|---|
| `"5" + 3` | `"53"` | `+` with a string **concatenates** |
| `"5" - 3` | `2` | `-` converts to numbers |
| `"3" * "4"` | `12` | Numeric conversion |
| `true + 1` | `2` | true → 1 |
| `[] + []` | `""` | Arrays → empty strings |
| `[] + {}` | `"[object Object]"` | |
| `[1, 2, 3] + ""` | `"1,2,3"` | |
| `"b" + "a" + +"a" + "a"` | `"baNaNa"` | `+"a"` is NaN |
| `typeof null` | `"object"` | A historic bug in JS |
| `typeof NaN` | `"number"` | NaN is a number value |
| `typeof []` | `"object"` | Use `Array.isArray()` |
| `typeof function(){}` | `"function"` | |
| `NaN === NaN` | `false` | NaN is not equal to anything; use `Number.isNaN()` |
| `0.1 + 0.2 === 0.3` | `false` | 0.1 + 0.2 = 0.30000000000000004 |
| `null == undefined` / `null === undefined` | `true` / `false` | |
| `0 == ""` · `"0" == false` · `[] == false` | `true` · `true` · `true` | Loose equality converts types |
| `null == 0` | `false` | null equals only undefined with `==` |
| `1 < 2 < 3` · `3 > 2 > 1` | `true` · `false` | (3 > 2) = true → true > 1 → 1 > 1 = false |
| `parseInt("10px")` · `Number("10px")` | `10` · `NaN` | parseInt stops at the first invalid character |
| `[10, 1, 2].sort()` | `[1, 10, 2]` | Default sort compares as **strings**; use `sort((a, b) => a - b)` |
| `Math.max()` | `-Infinity` | |
| `Boolean("false")` | `true` | Any non-empty string is truthy |

📝 **`==` (loose equality)** converts types before comparing; **`===` (strict equality)** also checks the type. Always prefer `===`.\
📝 **Falsy values (only these):** `false`, `0`, `-0`, `0n`, `""`, `null`, `undefined`, `NaN`. Everything else is truthy, including `"0"`, `"false"`, `[]` and `{}`.

### 7.4 Functions, objects and arrays

```js
function add(a, b) { return a + b; }        // declaration (hoisted)
const mul = function (a, b) { return a * b; };   // expression
const sq = x => x * x;                      // arrow function (ES6)

const acc = { owner: "Rahim", balance: 5000, deposit(amt) { this.balance += amt; } };
const { owner, balance } = acc;             // destructuring
const copy = { ...acc };                    // spread
const msg = `Balance: ${acc.balance}`;      // template literal

[1, 2, 3].map(x => x * 2);                  // [2, 4, 6]
[1, 2, 3, 4].filter(x => x % 2 === 0);      // [2, 4]
[1, 2, 3].reduce((s, x) => s + x, 0);       // 6
```

- **Arrow functions** have **no own `this`** (they use the surrounding `this`), no `arguments`, and cannot be constructors.
- **Closure:** a function **remembers the variables of the scope where it was created**, even after that scope has finished (used for private data, callbacks, counters).
- **`this`** depends on **how a function is called** (method call → the object; plain call → undefined in strict mode/global object; arrow → lexical).
- Objects and arrays are **reference types**: `let b = a; b.push(4);` also changes `a`.
- **Prototype-based inheritance:** objects inherit from other objects through the prototype chain; ES6 `class` syntax is a cleaner way to write it.
- **ES6+ features:** `let`/`const`, arrow functions, classes, template literals, destructuring, spread/rest (`...`), default parameters, **modules** (`import`/`export`), **Promises**, `async`/`await`, `Map`/`Set`, optional chaining (`a?.b`), nullish coalescing (`a ?? b`).

### 7.5 DOM and events

The **DOM (Document Object Model)** is the browser's **tree representation of the page**, which JavaScript can read and change.

```js
const el = document.getElementById("rate");          // by id
const items = document.querySelectorAll(".item");   // CSS selector (all matches)
el.textContent = "110.50";                           // change text (safe)
el.innerHTML = "<b>110.50</b>";                      // parse HTML (XSS risk with untrusted data)
el.classList.add("highlight");
el.addEventListener("click", e => console.log("clicked", e.target));
```

- **Events:** `click`, `submit`, `input`, `change`, `keydown`, `load`, `DOMContentLoaded`, `mouseover`.
- **Event propagation:** **capturing** phase (window → target) → target → **bubbling** phase (target → window). Events **bubble up** by default; `e.stopPropagation()` stops it; `e.preventDefault()` cancels the default action (e.g. form submission).
- **Event delegation:** attach one listener to a parent and use `e.target` to handle events from many children.
- **BOM (Browser Object Model):** `window`, `navigator`, `location`, `history`, `screen`.

### 7.6 Asynchronous JavaScript

JS is **single-threaded**; long tasks (network, timers) run **asynchronously** and their callbacks are queued.

**Evolution:** **callbacks** (risk of "callback hell") → **Promises** (`then`/`catch`; states **pending, fulfilled, rejected**) → **`async`/`await`** (asynchronous code that reads like synchronous code).

```js
async function getRates() {
    try {
        const res = await fetch("/api/rates");       // AJAX with the Fetch API
        if (!res.ok) throw new Error(res.status);
        return await res.json();
    } catch (err) {
        console.error(err);
    }
}
```

**Event loop order (verified):**
```js
console.log("A");
setTimeout(() => console.log("B"), 0);           // macrotask (task queue)
Promise.resolve().then(() => console.log("C"));  // microtask
console.log("D");
// Output: A D C B
```
📝 Synchronous code runs first; then **all microtasks** (Promise callbacks); then **macrotasks** (setTimeout, events), even with a 0 ms delay.

**AJAX (Asynchronous JavaScript and XML):** updating part of a page **without reloading** it, using `XMLHttpRequest` (older) or **`fetch`** (modern). Despite the name, data is usually **JSON** today.

### 7.7 JSON

**JSON (JavaScript Object Notation)** is a lightweight, text-based data-interchange format.

```json
{ "accNo": "0123456789", "balance": 5000.75, "active": true, "tags": ["savings"], "nominee": null }
```

- Types: **string** (double quotes only), **number**, **boolean**, **null**, **object**, **array**. No functions, no comments, no `undefined`, no dates (use strings), no trailing commas.
- `JSON.stringify(obj)` → JSON text; `JSON.parse(text)` → object. MIME type `application/json`.

### 7.8 Frameworks and related tools

| Tool | Type |
|---|---|
| **React** (Meta) | UI **library**; components, **virtual DOM**, JSX |
| **Angular** (Google) | Full **framework** (TypeScript, two-way binding, dependency injection) |
| **Vue.js** | Progressive framework |
| Next.js, Nuxt | Server-side rendering frameworks for React/Vue |
| **jQuery** | Older library that simplified DOM manipulation and AJAX |
| **TypeScript** (Microsoft) | JavaScript **with static types**, compiled to JS |
| **Node.js** | JS runtime for servers; **npm** = package manager; **Express** = web framework |
| Webpack, Vite | Bundlers/build tools |

---

## 🟠 8. Server-side programming and web application stacks

### 8.1 Client-side vs server-side

| Basis | Client-side scripting | Server-side scripting |
|---|---|---|
| Runs on | **Browser** | **Web/application server** |
| Languages | **JavaScript** (plus HTML/CSS, WebAssembly) | **PHP, Java (Servlets, JSP, Spring), C# (ASP.NET), Python (Django, Flask), Node.js, Ruby on Rails, Go** |
| Source visible to the user | **Yes** | **No** (only the output HTML) |
| Database access | No direct access | **Yes** |
| Use | Interactivity, validation for usability, UI updates | Business logic, authentication, database, payments |
| Security | Cannot be trusted | Enforces security |

### 8.2 Server-side technologies

| Technology | Notes |
|---|---|
| **CGI** (Common Gateway Interface) | Oldest way to run programs for web requests; a new process per request (slow) |
| **PHP** (Rasmus Lerdorf, 1995) | Embedded in HTML; runs WordPress, Laravel framework |
| **Java Servlets / JSP** | Servlets are Java classes handling requests in a container (Tomcat); JSP = HTML with embedded Java; **Spring Boot** is the modern Java framework (widely used in banking) |
| **ASP.NET / ASP.NET Core** (Microsoft) | C#; MVC and Web API |
| **Python: Django, Flask, FastAPI** | Django = "batteries included" MVT framework |
| **Node.js + Express** | JavaScript on the server; non-blocking I/O; good for real-time apps |
| Ruby on Rails | Convention over configuration |

**Servlet life cycle:** `init()` (once) → `service()` (each request: calls `doGet`, `doPost`) → `destroy()` (once).

### 8.3 Stacks

| Stack | Components |
|---|---|
| **LAMP** | **L**inux, **A**pache, **M**ySQL, **P**HP (or Perl/Python) |
| WAMP / XAMPP | Windows or cross-platform versions of LAMP |
| **MEAN** | **M**ongoDB, **E**xpress, **A**ngular, **N**ode.js |
| **MERN** | MongoDB, Express, **R**eact, Node.js |
| Java enterprise | Spring Boot + Oracle/PostgreSQL + Angular/React |

### 8.4 Rendering approaches and app types

| Term | Meaning |
|---|---|
| **Static website** | Fixed HTML files; same for every visitor; fast, cheap, secure (static site generators) |
| **Dynamic website** | Pages generated per request from a database (news sites, online banking) |
| **SSR** (Server-Side Rendering) | Server builds the HTML → fast first load, good SEO |
| **CSR** (Client-Side Rendering) | Browser builds the page with JavaScript |
| **SPA** (Single-Page Application) | One HTML page; JS updates the view without full reloads (Gmail, React apps) |
| **MPA** (Multi-Page Application) | Each action loads a new page |
| **PWA** (Progressive Web App) | A website that **works offline**, can be **installed** and send push notifications, using **service workers** and a web app manifest; must use HTTPS |
| **CMS** (Content Management System) | Lets non-programmers manage content: **WordPress**, Drupal, Joomla |
| Hybrid mobile app | Web technologies inside a native shell (Ionic); cross-platform frameworks: Flutter, React Native |

**MVC in web frameworks:** the **controller** receives the HTTP request, asks the **model** (data/business logic, often through an **ORM** such as Hibernate or Django ORM) for data, and returns a **view** (HTML template) or JSON.

### 8.5 Web hosting

**Shared hosting** (many sites on one server: cheap) · **VPS** (virtual private server) · **dedicated server** · **cloud hosting** (scalable: AWS, Azure, GCP) · **colocation** (your server in a provider's data centre). Banks typically use their own data centres or regulated cloud arrangements.

---

## 🟠 9. Web services and APIs: REST, SOAP, JSON, XML

### 9.1 Web services and APIs

A **web service** is software that lets machines communicate over a network using web protocols (HTTP) and standard formats (XML/JSON). An **API** (Application Programming Interface) defines how software components interact. Banks use APIs for mobile apps, **open banking**, MFS integration, payment gateways and utility bill aggregation.

### 9.2 REST

**REST (Representational State Transfer)** is an **architectural style** (Roy Fielding's PhD thesis, 2000), not a protocol. Resources are identified by **URLs** and manipulated with **HTTP methods**.

**REST constraints:** **client-server**, **stateless** (each request carries all needed information), **cacheable**, **uniform interface** (resource URLs, standard methods, representations, HATEOAS), **layered system**, code on demand (optional).

| Action | Method and URL | Success code |
|---|---|---|
| List accounts | `GET /accounts` | 200 |
| Get one account | `GET /accounts/101` | 200 |
| Create an account | `POST /accounts` | **201 Created** |
| Replace account 101 | `PUT /accounts/101` | 200 / 204 |
| Update part of it | `PATCH /accounts/101` | 200 |
| Delete it | `DELETE /accounts/101` | 204 |

📝 Good REST URLs use **nouns** (resources), not verbs: `POST /transfers`, not `/doTransfer`. Versioning: `/api/v1/…`. **RESTful** = an API that follows REST constraints.

### 9.3 SOAP

**SOAP (Simple Object Access Protocol)** is a **protocol** for exchanging **XML** messages, usually over HTTP (also SMTP, JMS).
- Message = **Envelope** (root) → optional **Header** (security, transactions) → **Body** (payload) → optional **Fault** (errors).
- **WSDL** (Web Services Description Language): XML **contract** describing the service's operations and messages.
- **UDDI:** registry for discovering services (rarely used now).
- **WS-Security**, WS-ReliableMessaging, WS-AtomicTransaction: built-in enterprise standards → still used in **banking, insurance and government** integrations.

| Basis | **REST** | **SOAP** |
|---|---|---|
| Type | **Architectural style** | **Protocol** |
| Data format | **JSON** (also XML, HTML, text) | **XML only** |
| Transport | HTTP | HTTP, SMTP, JMS, TCP |
| Contract | Optional (OpenAPI/Swagger) | **Mandatory WSDL** |
| Operations | HTTP methods on resources | Named operations in the body |
| State | Stateless | Can be stateful |
| Performance | **Lightweight, fast**, cacheable | Heavier (XML envelope) |
| Security | HTTPS, OAuth, JWT | **WS-Security** (message-level) + HTTPS |
| Error handling | HTTP status codes | SOAP Fault |
| Best for | Web/mobile apps, public APIs, microservices | Enterprise systems needing formal contracts, ACID transactions, message-level security |

### 9.4 Other API styles

- **GraphQL** (Meta, 2015): the client asks for **exactly the fields it needs** from a **single endpoint**; avoids over-fetching and under-fetching.
- **gRPC** (Google): high-performance RPC using **Protocol Buffers** (binary) over HTTP/2; used between microservices.
- **WebSocket:** a **persistent, full-duplex** connection over a single TCP connection (starts with an HTTP **Upgrade** handshake, status **101**; `ws://` and `wss://`). Used for chat, live exchange rates and dashboards, notifications.

| Technique | How the client gets new data |
|---|---|
| Polling | Repeatedly asks at intervals (wasteful) |
| Long polling | Server holds the request until data is available |
| **Server-Sent Events (SSE)** | Server pushes over one HTTP connection (**one-way**) |
| **WebSocket** | **Two-way**, real-time |
| **Webhook** | The **server calls the client's URL** when an event happens (e.g. a payment gateway notifies a merchant of a successful payment) |

- **API documentation:** **OpenAPI/Swagger**. **API gateway:** authentication, rate limiting, routing, logging. **Rate limiting** returns **429 Too Many Requests**.
- **RPC** (Remote Procedure Call): call a function on another machine as if it were local (XML-RPC, JSON-RPC, gRPC).

### 9.5 XML

**XML (eXtensible Markup Language)** is a markup language for **storing and transporting data**, with **user-defined tags** (HTML has predefined tags for **displaying** data).

```xml
<?xml version="1.0" encoding="UTF-8"?>
<account id="101">
    <owner>Rahim</owner>
    <balance currency="BDT">5000.75</balance>
</account>
```

**Well-formed XML rules:** exactly **one root element**; every start tag has an end tag (or is self-closing `<br/>`); proper nesting; **case-sensitive** tags; attribute values in quotes.\
**Valid XML** = well-formed **and** conforms to a schema (**DTD** or **XSD**).

| Related technology | Purpose |
|---|---|
| **DTD** (Document Type Definition) | Older way to define XML structure |
| **XSD** (XML Schema Definition) | Defines structure **and data types** (written in XML) |
| **XPath** | Query/navigate XML (`/account/balance`) |
| **XSLT** | Transform XML into HTML, text or other XML |
| DOM / SAX parsers | DOM loads the whole tree in memory; **SAX** is event-based streaming (low memory) |
| Namespaces | Avoid tag-name conflicts (`xmlns`) |

| Basis | **JSON** | **XML** |
|---|---|---|
| Format | Key-value pairs, arrays | Tagged elements and attributes |
| Size and speed | **Lighter, faster to parse** | Verbose, heavier |
| Data types | String, number, boolean, null, object, array | All text (types via XSD) |
| Arrays | **Native** | No native arrays (repeated elements) |
| Comments | ❌ | ✅ |
| Schemas and namespaces | JSON Schema (optional) | **XSD, namespaces** (mature) |
| Querying/transforming | Less standard | XPath, XQuery, XSLT |
| Typical use | REST APIs, web and mobile apps | SOAP, configuration, documents, **ISO 20022** financial messages |

📝 **HTML vs XML:** HTML **displays** data with **predefined** tags and is forgiving of errors; XML **stores/transports** data with **user-defined** tags and is strict.

---

## 🟢 10. Web security essentials

Details of attacks and defences are in `06_Security_Notes` §9. A summary for web developers:

| Threat | Main defence |
|---|---|
| Eavesdropping, MITM | **HTTPS (TLS)** everywhere + **HSTS** |
| **SQL injection** | **Parameterised queries** |
| **XSS** | Output encoding, **CSP**, HttpOnly cookies |
| **CSRF** | Anti-CSRF tokens, **SameSite** cookies |
| Clickjacking | `X-Frame-Options: DENY` or CSP `frame-ancestors` |
| Session hijacking | Secure/HttpOnly cookies, regenerate session ID at login, timeouts |
| Broken access control / IDOR | Server-side authorisation checks on every request |
| Brute force on login/OTP | Rate limiting, account lockout, CAPTCHA, MFA |
| Sensitive data in caches | `Cache-Control: no-store` on authenticated pages |
| Vulnerable libraries | Keep dependencies updated; dependency scanning |
| Misconfiguration | Disable directory listing, hide stack traces, remove default accounts |

- **Same-origin policy** and **CORS** (§3.7).
- **CAPTCHA** ("Completely Automated Public Turing test to tell Computers and Humans Apart") blocks bots.
- **OWASP Top 10** lists the main web risks (A01 Broken Access Control).

---

## 🟢 11. Performance, SEO, accessibility and other web terms

### 11.1 How a browser loads a page

1. User enters a URL → browser checks its cache → **DNS lookup** → **TCP connection** (+ **TLS handshake** for HTTPS).
2. Browser sends an **HTTP request**; the server returns HTML.
3. Browser **parses HTML → DOM** and **CSS → CSSOM**, combines them into the **render tree**, computes **layout** (reflow), then **paints** pixels and composites layers.
4. `<script>` tags block parsing unless marked **`async`** (run as soon as downloaded) or **`defer`** (run after parsing, in order).

**Browser engines:** **Blink** (Chrome, Edge, Opera), **Gecko** (Firefox), **WebKit** (Safari). JS engines: V8, SpiderMonkey, JavaScriptCore.

### 11.2 Web performance techniques

Minify and bundle CSS/JS · compress responses (**gzip, Brotli**) · cache with proper headers and a **CDN** · optimise images (WebP, responsive images) · **lazy loading** (`loading="lazy"`) · reduce HTTP requests · use HTTP/2 or HTTP/3 · server-side caching (Redis) · database indexing.\
**Core Web Vitals** (Google): **LCP** (Largest Contentful Paint: loading), **INP** (Interaction to Next Paint: responsiveness), **CLS** (Cumulative Layout Shift: visual stability).

### 11.3 SEO

**Search Engine Optimisation** improves a site's ranking in organic (unpaid) search results.
- **On-page:** relevant content, `<title>`, meta description, headings, semantic HTML, `alt` text, fast loading, mobile-friendliness, clean URLs.
- **Off-page:** quality **backlinks** from other sites.
- **Technical:** `robots.txt` (tells crawlers what not to crawl), **XML sitemap**, canonical URLs, HTTPS.
- **SEM** = search engine marketing (paid ads); **SERP** = search engine results page. Search engines work by **crawling** (spiders/bots), **indexing** and **ranking** (Google's original algorithm: **PageRank**).

### 11.4 E-commerce models

| Model | Example |
|---|---|
| **B2C** (business-to-consumer) | Online shops, internet banking for customers |
| **B2B** (business-to-business) | Supplier portals, corporate banking |
| **C2C** (consumer-to-consumer) | Marketplaces for second-hand goods |
| C2B | Freelancers selling services to firms |
| **B2G / G2B** | e-Procurement (e-GP), tax portals |
| **G2C** | Government services to citizens (online forms, e-passport applications) |

Payment options and gateways are covered in `07_Fintech_Notes` §4.3.

### 11.5 Other Internet services and terms

- **Email** (SMTP, POP3, IMAP), **FTP/SFTP**, **VoIP**, **IPTV**, **instant messaging**, video conferencing, **Telnet/SSH**: protocol details in `01_Networking_Notes`.
- **Search engine**, **web portal** (gateway to many services), **blog**, **wiki** (collaboratively edited: Wikipedia), **RSS** (web feed format), **podcast**, **social media**.
- **Web browser** (client software: Chrome, Firefox, Edge, Safari) vs **search engine** (a website: Google, Bing).
- **Hyperlink** (a link to another resource), **hypertext** (text with links), **hypermedia** (links in images, audio, video).
- **Cookies consent** and privacy laws (GDPR).
- **Web 3.0**, blockchain and the metaverse: `11_EmergingTech_Notes`.

---

## ⚠️ 12. Exam traps and quick revision

### Exam traps

1. **401** = not authenticated; **403** = authenticated but not permitted.
2. **301** = permanent redirect; **302** = temporary; **304** = use the cached copy.
3. **502** = bad response from upstream; **503** = service unavailable (overload/maintenance); **504** = upstream timeout.
4. **PUT and DELETE are idempotent; POST is not.** GET and HEAD are safe.
5. HTTP is **stateless**; state is kept with cookies, sessions or tokens.
6. **Sessions live on the server**; cookies live in the browser (~4 KB each).
7. `HttpOnly` blocks JavaScript access (XSS); `Secure` = HTTPS only; `SameSite` limits CSRF.
8. A **JWT is signed, not encrypted**: anyone can read the payload.
9. **OAuth 2.0 = authorisation**; **OpenID Connect = authentication**.
10. The URL **fragment** (`#…`) is never sent to the server.
11. HTTP/2 = binary + **multiplexing**; HTTP/3 = **QUIC over UDP**; HTTP/1.1 introduced persistent connections and the `Host` header.
12. `<br>`, `<img>`, `<input>`, `<hr>`, `<meta>` are **void** elements (no closing tag).
13. `<div>` is block; `<span>` is inline. `<th>` = header cell, `<td>` = data cell.
14. CSS priority: `!important` > inline > ID > class/pseudo-class/attribute > element; equal specificity → later rule wins.
15. Content-box width = content only; border-box width includes padding and border.
16. `display: none` removes the element's space; `visibility: hidden` keeps it.
17. `position: absolute` is relative to the nearest **positioned** ancestor; `fixed` is relative to the **viewport**.
18. `typeof null` is `"object"`; `NaN === NaN` is false; `"5" + 3 = "53"` but `"5" - 3 = 2`.
19. `var` is function-scoped and hoisted as undefined; `let`/`const` are block-scoped (TDZ).
20. **REST is an architectural style (JSON/XML)**; **SOAP is a protocol (XML only, WSDL)**. XML **transports** data; HTML **displays** it.

### Quick revision table

| Topic | Remember |
|---|---|
| Internet vs Web | Network (ARPANET 1969, TCP/IP 1983) vs service (Berners-Lee, CERN, 1989) |
| Bangladesh | Internet June 1996 (VSAT) · SEA-ME-WE 4 2006 (Cox's Bazar) · SEA-ME-WE 5 2017 (Kuakata) · .bd by BTCL |
| URL parts | scheme://host:port/path?query#fragment |
| Tiers | 2-tier: client ↔ DB · 3-tier: presentation → logic → data |
| Methods | GET read · POST create · PUT replace · PATCH partial · DELETE remove |
| Status classes | 1xx info · 2xx success · 3xx redirect · 4xx client error · 5xx server error |
| Key codes | 200 · 201 · 204 · 301 · 302 · 304 · 400 · 401 · 403 · 404 · 429 · 500 · 502 · 503 · 504 |
| HTTP versions | 1.1 keep-alive · 2 multiplexing, binary · 3 QUIC/UDP |
| Storage | Cookie 4 KB, sent every request · localStorage persistent · sessionStorage per tab · session on server |
| Auth | Session ID cookie (stateful) vs JWT bearer token (stateless) · OAuth = authorisation · OIDC = authentication |
| HTML5 | Semantic tags · new input types · audio/video/canvas/svg · Web Storage |
| CSS | Specificity 1000/100/10/1 · box model · flex (1-D) vs grid (2-D) · media queries |
| JS | `===` strict · falsy list · event loop: sync → microtasks → macrotasks |
| APIs | REST (style, stateless, JSON) vs SOAP (protocol, XML, WSDL) · GraphQL · gRPC · WebSocket (full-duplex) |
| Stacks | LAMP · MEAN · MERN |
