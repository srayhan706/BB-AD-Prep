# 🕸️ Client-Server, Web Programming and Internet: Revision Notes for Bangladesh Bank AD (ICT)

> **Priority:** Rank **10 of 12** · 🟠 **P2** · about **4–5 of 70** Preliminary MCQs.\
> **Practice:** `Preliminary/ICT/06 - Client-Server, Web Programming and Internet/Web_MCQ` · **Written:** `Written/ICT/13 - Web Technology and Internet/Web_Written`\
> **Key:** 🔴 P1 = must know · 🟠 P2 = know well · 🟢 P3 = quick read. JavaScript outputs below were checked by running them.

---

## 🔴 1. HTTP

| Method | Use | Safe | Idempotent |
|---|---|---|---|
| GET | Read a resource | ✅ | ✅ |
| POST | Create / submit data | ❌ | ❌ |
| PUT | Replace a resource | ❌ | ✅ |
| PATCH | Partial update | ❌ | ❌ |
| DELETE | Remove | ❌ | ✅ |
| HEAD / OPTIONS | Headers only / allowed methods | ✅ | ✅ |

| Code | Meaning | Code | Meaning |
|---|---|---|---|
| 1xx | Informational | 400 | Bad Request |
| **200** | OK | **401** | Unauthorized (**not authenticated**) |
| **201** | Created | **403** | Forbidden (**authenticated but not allowed**) |
| 204 | No Content | **404** | Not Found |
| **301** | Moved Permanently | 405 | Method Not Allowed |
| **302** | Found (temporary redirect) | 429 | Too Many Requests |
| 304 | Not Modified (use cache) | **500** | Internal Server Error |
| | | 502 / **503** / 504 | Bad Gateway / **Service Unavailable** / Gateway Timeout |

- HTTP is **stateless**; state is kept with cookies, sessions or tokens.
- **Versions:** HTTP/1.1 (persistent connections) · HTTP/2 (binary, **multiplexing**, header compression) · HTTP/3 (over **QUIC/UDP**).
- GET sends data in the URL (visible, length-limited, cacheable); POST sends it in the body.

## 🔴 2. Client-server architecture

- **2-tier:** client ↔ database server. **3-tier:** presentation (browser) → **application/business logic** (app server) → data (database). N-tier adds more layers (e.g. API gateway).
- **Thin client** (logic on server, e.g. browser) vs **thick/fat client** (logic on client). **P2P:** every node is both client and server.
- **Web server** (Apache, Nginx, IIS: serves HTTP) vs **application server** (Tomcat, JBoss: runs business logic).
- **URL parts:** `https://www.bb.org.bd:443/en/index.php?lang=en#top` → scheme · host (subdomain + domain + TLD) · port · path · query string · fragment.

| | Cookie | Session | localStorage |
|---|---|---|---|
| Stored at | Browser | **Server** (ID in a cookie) | Browser |
| Size | ~4 KB | Server-limited | ~5–10 MB |
| Sent with every request | Yes | Only the ID | No |
| Expiry | Set by `Expires`/`Max-Age` | On logout/timeout | Until cleared |

**Secure cookie flags:** `HttpOnly` (no JS access, limits XSS) · `Secure` (HTTPS only) · `SameSite` (limits CSRF).

## 🟠 3. HTML and CSS

- `<!DOCTYPE html>` = HTML5. **Semantic tags:** `<header> <nav> <main> <section> <article> <aside> <footer>`. New in HTML5: `<canvas> <video> <audio> <svg>`, input types (`email`, `date`, `number`, `range`), `localStorage`.
- **Block** (`div`, `p`, `h1`, `ul`) vs **inline** (`span`, `a`, `img`, `strong`). `<a href>` link · `<img src alt>` · `<form action method>`.
- **CSS types:** inline > internal (`<style>`) > external (`<link>`) when specificity is equal; the last rule wins.
- **Specificity:** inline style 1000 · ID 100 · class/attribute/pseudo-class 10 · element 1 · `!important` overrides all.
- **Box model:** content + padding + border + margin. `box-sizing: border-box` includes padding and border in the width.
- **position:** static (default) · relative (offset from itself) · absolute (to nearest positioned ancestor) · fixed (viewport) · sticky. Layout: **Flexbox** (1-D), **Grid** (2-D). Responsive design: media queries.

## 🟠 4. JavaScript

| Expression | Result |
|---|---|
| `"5" + 3` | `"53"` (string concatenation) |
| `"5" - 3` | `2` (numeric conversion) |
| `typeof null` | `"object"` (a known JS bug) |
| `typeof NaN` | `"number"` |
| `NaN === NaN` | `false` |
| `0.1 + 0.2 === 0.3` | `false` (floating point) |

- `var` = function scope, hoisted · `let`/`const` = block scope. `==` compares after type conversion; `===` checks type too.
- **DOM:** tree of the page; `document.getElementById()`, `querySelector()`. **Events** bubble from child to parent.
- **Async:** callbacks → Promises → `async`/`await`. **AJAX** = updating parts of a page without reloading (XMLHttpRequest / `fetch`).
- JavaScript runs in the browser (client-side); **Node.js** runs it on the server. PHP, Python, Java, ASP.NET are server-side.

## 🟠 5. APIs, data formats and authentication

| REST | SOAP |
|---|---|
| Architectural style | Protocol |
| JSON (also XML) | **XML only** |
| Uses HTTP methods on resources (URLs) | Uses WSDL contract, envelope |
| Lightweight, stateless, cacheable | Heavier; WS-Security, ACID transactions |

- **JSON vs XML:** JSON is lighter, native to JS, supports arrays; XML supports attributes, namespaces, schemas (XSD).
- **OAuth 2.0** = **authorisation** (delegated access, "Login with Google" grants a token). **OpenID Connect** = authentication on top of OAuth. **JWT** = `header.payload.signature` (Base64URL; **signed, not encrypted**).
- **CORS:** server headers allow a browser page from another origin to call the API. **WebSocket:** full-duplex, persistent connection (chat, live prices).

## 🟢 6. Internet facts

- **ARPANET** 1969 · TCP/IP adopted 1 January 1983 · **WWW** by **Tim Berners-Lee** at CERN (proposed 1989). HTML, HTTP and URL are his inventions.
- **Bangladesh:** online internet in **June 1996** (VSAT); first submarine cable **SEA-ME-WE 4 (2006)**, second **SEA-ME-WE 5 (2017)**. The `.bd` ccTLD is run by **BTCL**.
- **CDN:** copies content to edge servers near users (faster, absorbs DDoS). **PWA:** web app that works offline and can be installed. **SEO:** improving search ranking.
- **Web 1.0** read-only · **Web 2.0** read-write, social · **Web 3.0** semantic/decentralised.
- **Intranet** = private network inside an organisation; **extranet** = intranet opened to partners.

## ⚠️ Exam traps

- **401** = not logged in; **403** = logged in but not permitted.
- PUT is idempotent; POST is not.
- A JWT is readable by anyone (Base64): never put secrets in it.
- `<br>` and `<img>` are empty (void) elements with no closing tag.
- Sessions live on the **server**; cookies live in the **browser**.
