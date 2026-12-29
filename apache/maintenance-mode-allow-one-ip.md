# A 503 maintenance page for everyone except your own IP, on current Apache

Taking a site down for maintenance while you can still browse it takes three things together: a status code that says "temporarily unavailable", a real page instead of Apache's plain error text, and an exception for your own IP address. The usual recipe is a few lines of `mod_rewrite`, the Apache module that rewrites or refuses requests by rule. This entry explains each line, and fixes two side effects of the version often copied around.

## The recipe

It goes in the site's `<VirtualHost>` block, and needs `mod_rewrite` and `mod_headers` enabled:

```apache
RewriteEngine On

# 203.0.113.42 is a documentation address (RFC 5737): put your own IP here
RewriteCond %{REMOTE_ADDR} !^203\.0\.113\.42$
RewriteCond %{REQUEST_URI} !^/maintenance/
RewriteRule ^ - [R=503,L]

ErrorDocument 503 /maintenance/index.html
Header always set Retry-After "3600" "expr=%{REQUEST_STATUS} == 503"
```

`ErrorDocument` names the page to send with a given status. `Retry-After` is the response header that tells a client, such as a search engine's crawler, how many seconds to wait before trying again.

What each kind of request gets:

| Request | Status | `Retry-After` | Content |
|---|---|---|---|
| a visitor, any path | 503 | 3600 | the maintenance page |
| a visitor, `/maintenance/style.css` | 200 | none | the page's stylesheet |
| your IP, any path | 200 | none | the site |

## Why `- [R=503,L]` returns 503 and not a redirect

`R` is documented as a *redirect* flag: it normally sends the browser to a new URL. Here the target is `-`, which means "don't change the path". Per [the `mod_rewrite` flags documentation](https://httpd.apache.org/docs/2.4/rewrite/flags.html):

> The status code specified need not necessarily be a redirect (3xx) status code. However, if a status code is outside the redirect range (300-399) then the substitution string is dropped entirely, and rewriting is stopped as if the `L` were used.

503 is outside 300-399, so Apache returns it directly. `L` ("last", stop rewriting) is redundant here, and only makes the intent visible. 403 and 410 have flags of their own, `[F]` and `[G]`; 503 has none, so `R=503` is the way to get it.

## Why the maintenance directory is excluded

`ErrorDocument 503 /maintenance/index.html` makes Apache request that page internally. Without the second `RewriteCond`, that internal request matches the rule too and becomes another 503, which asks for the page again. Apache stops after ten rounds, the default of [`LimitInternalRecursion`](https://httpd.apache.org/docs/2.4/mod/core.html#limitinternalrecursion), and logs:

```text
AH00124: Request exceeded the limit of 10 internal redirects due to probable configuration error.
```

The visitor still gets a 503, with Apache's default text and "Additionally, a 503 Service Unavailable error was encountered while trying to use an ErrorDocument to handle the request."

Many copies of this recipe exclude only one file, `!^/maintenance\.html$`. The page then works, but its own stylesheet and images are refused with a 503. Excluding a directory lets the page load what sits beside it.

```mermaid
flowchart TD
    REQ[Request arrives] --> IPCHK{REMOTE_ADDR is<br/>your IP?}
    IPCHK -->|Yes| SERVE[Site serves normally]
    IPCHK -->|No| PATHCHK{Path is under<br/>/maintenance/?}
    PATHCHK -->|Yes| SERVEPAGE[File served, no rule matches]
    PATHCHK -->|No| RULE["RewriteRule matches:<br/>status 503"]
    RULE --> ED["ErrorDocument 503:<br/>internal request for<br/>/maintenance/index.html"]
    ED --> PATHCHK
```

## Why `Header` has `always` and a condition

**The condition** keeps `Retry-After` on the 503 responses. Without `"expr=%{REQUEST_STATUS} == 503"`, Apache adds the header to every response, including the normal 200 pages your own IP gets and the maintenance page's stylesheet.

**`always`** decides which of two internal tables the header goes in. Per [the `mod_headers` documentation](https://httpd.apache.org/docs/2.4/mod/mod_headers.html#header), headers in the `always` table "are added to the response even on error, and persisted across internal redirects (for example, ErrorDocument handlers)"; the default table, `onsuccess`, is for successful responses. Whether leaving `always` out loses the header depends on what `ErrorDocument` points to:

| `ErrorDocument 503` | `Header set` | `Header always set` |
|---|---|---|
| a page, `/maintenance/index.html` | sent | sent |
| a text, `"Back soon"` | **missing** | sent |

With a page, the internal request that fetches it succeeds, and its `onsuccess` headers are sent. With a text there is no such request. `always` covers both.

## Behind a proxy, `REMOTE_ADDR` is the proxy

`REMOTE_ADDR` is the address that opened the connection to Apache. Behind Cloudflare, a load balancer or any reverse proxy (a server that receives the requests and passes them on), that's the proxy's address, so the exception for your own IP never matches. [`mod_remoteip`](https://httpd.apache.org/docs/2.4/mod/mod_remoteip.html) replaces it with the visitor's address, read from a header set by a proxy you declare as trusted.

## Why not `Require ip`

`Require` is Apache 2.4's own way to allow or refuse by IP address, but it's an *authorization* rule: a visitor it refuses gets 403 Forbidden. A 403 says the visitor isn't allowed, and a 503 says the site will be back, which is what crawlers and monitoring need to know during maintenance.

## Sources

- Apache HTTP Server 2.4: [rewrite flags](https://httpd.apache.org/docs/2.4/rewrite/flags.html), [`ErrorDocument` and `LimitInternalRecursion`](https://httpd.apache.org/docs/2.4/mod/core.html), [`Header`](https://httpd.apache.org/docs/2.4/mod/mod_headers.html#header), [expressions](https://httpd.apache.org/docs/2.4/expr.html), [`mod_remoteip`](https://httpd.apache.org/docs/2.4/mod/mod_remoteip.html), [`mod_authz_core`](https://httpd.apache.org/docs/2.4/mod/mod_authz_core.html).
- [RFC 9110](https://www.rfc-editor.org/rfc/rfc9110.html): the 503 status and `Retry-After`.
- [RFC 5737](https://www.rfc-editor.org/rfc/rfc5737): addresses reserved for documentation.

*Run on 29 December 2026 with Apache 2.4.58 on Ubuntu 24.04, in a cloud container; the current release is 2.4.72. Not run: `mod_remoteip` and `Require`.*
