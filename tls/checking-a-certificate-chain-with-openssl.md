# Diagnosing "works in some browsers, fails in others" with a missing intermediate

A site loads in one browser and fails TLS verification in another, in `curl` or in a Java client. The usual cause is a server that sends its own certificate without the intermediate one that vouches for it. This entry builds that broken chain locally, shows what `openssl` prints before and after the fix, and explains why some clients don't notice.

Three kinds of certificate make up a **chain**:

- The **leaf** is the site's own certificate, issued for its host name.
- An **intermediate** belongs to the certificate authority (CA) and signs leaves. There can be more than one.
- The **root** signs the intermediate. Clients don't receive it from the server: they already have it in their **trust store**, the list of root certificates the system or the browser trusts.

A client has to link the leaf to a root it trusts. If the server leaves the intermediate out, the client has to get it somewhere else, or fail.

## Look at what the server sends

```sh
openssl s_client -connect example.com:443 -servername example.com </dev/null
```

`-servername` sends the host name in the TLS handshake (SNI, *Server Name Indication*), so that a server with several certificates picks the right one. `</dev/null` closes the connection right after the handshake.

Two parts of the output matter. The **certificate chain** lists what the server sent, numbered from the leaf, with the subject (`s:`) and the issuer (`i:`) of each. The **verify return code**, near the end, is the result on this machine:

```text
Certificate chain
 0 s:CN = example.test
   i:CN = Test Intermediate CA
...
Verify return code: 21 (unable to verify the first certificate)
```

One entry, whose issuer isn't in the list: the intermediate is missing. The list is printed with or without `-showcerts`. That option adds the certificates themselves in PEM format, the `BEGIN CERTIFICATE` text blocks, which you need to save them (below).

## The same server, before and after the fix

With a throwaway root, intermediate and leaf for `example.test`, a server that sends only the leaf:

```sh
openssl s_server -accept 14443 -cert leaf.crt -key leaf.key -quiet &

openssl s_client -connect 127.0.0.1:14443 \
  -servername example.test -CAfile root.crt </dev/null
```

```text
 0 s:CN = example.test
   i:CN = Test Intermediate CA
Verification error: unable to verify the first certificate
Verify return code: 21 (unable to verify the first certificate)
```

The same server with the intermediate added, and the same client:

```sh
openssl s_server -accept 14444 -cert leaf.crt -key leaf.key \
  -cert_chain inter.crt -quiet &

openssl s_client -connect 127.0.0.1:14444 \
  -servername example.test -CAfile root.crt </dev/null
```

```text
 0 s:CN = example.test
   i:CN = Test Intermediate CA
 1 s:CN = Test Intermediate CA
   i:CN = Test Root CA
Verification: OK
Verify return code: 0 (ok)
```

The root isn't in the list, and doesn't need to be: a client that trusts it already has it.

## Why "it works for me" doesn't settle it

`Verify return code: 0` doesn't say that the server's chain is complete. It says that this machine could build a chain from what the server sent *plus* what it already had. Against the broken server above, a client whose `-CAfile` holds the root and the intermediate also gets `0 (ok)`.

That's what happens in the browser that "works". Some clients already have the intermediate: Firefox, for example, [downloads the known intermediates in advance](https://blog.mozilla.org/security/2020/11/13/preloading-intermediate-ca-certificates-into-firefox/). Others fetch it when it's missing, from the address the leaf gives in its *Authority Information Access* field ([RFC 5280](https://www.rfc-editor.org/rfc/rfc5280#section-4.2.2.1)). `openssl s_client` did neither here: it failed until the server, or its own `-CAfile`, supplied the intermediate.

So count the certificates in the list rather than trusting the return code:

```mermaid
flowchart TD
    SRV[Server sends its certificates] --> COUNT{Is each issuer in the list,<br/>up to one signed by a root?}
    COUNT -->|No: leaf only| RISK[Verifies only if the client has<br/>the intermediate or fetches it]
    COUNT -->|Yes| SAFE[Verifies on every client<br/>that trusts the root]
    RISK --> INCONSISTENT[Works in some browsers,<br/>fails in curl or Java]
```

## Save the chain and inspect it

```sh
openssl s_client -showcerts -connect example.com:443 -servername example.com </dev/null 2>/dev/null \
  | sed -n '/BEGIN CERTIFICATE/,/END CERTIFICATE/p' > chain.pem

openssl crl2pkcs7 -nocrl -certfile chain.pem | openssl pkcs7 -print_certs -noout
```

```text
subject=CN = example.test
issuer=CN = Test Intermediate CA

subject=CN = Test Intermediate CA
issuer=CN = Test Root CA
```

`openssl x509` reads only the first certificate of a file, hence the detour: `crl2pkcs7 -nocrl` wraps all of them in one PKCS#7 container (a format for bundles of certificates), and `pkcs7 -print_certs -noout` prints the subject and issuer of each. For the dates and host names of one certificate, see [the `openssl x509` entry](openssl-checking-cert-dates-and-details.md).

To check that an intermediate file is the right one before installing it, give it to `openssl verify` as `-untrusted`, meaning "use this to build the chain, but don't trust it by itself":

```sh
openssl verify -CAfile root.crt leaf.crt
openssl verify -CAfile root.crt -untrusted inter.crt leaf.crt
```

```text
CN = example.test
error 20 at 0 depth lookup: unable to get local issuer certificate
error leaf.crt: verification failed
leaf.crt: OK
```

## Fix it on the server

The repair belongs in the configuration of the server or load balancer: point it at a file that holds the leaf followed by the intermediate, which Certbot, for example, calls `fullchain.pem`, instead of the leaf alone. Adding the intermediate to one client only fixes that client.

## Sources

- OpenSSL: [`s_client`](https://docs.openssl.org/3.0/man1/openssl-s_client/), [verification options](https://docs.openssl.org/3.0/man1/openssl-verification-options/) (`-untrusted`), [`crl2pkcs7`](https://docs.openssl.org/3.0/man1/openssl-crl2pkcs7/).
- [RFC 5280, section 4.2.2.1](https://www.rfc-editor.org/rfc/rfc5280#section-4.2.2.1): Authority Information Access.
- Mozilla: [Preloading Intermediate CA Certificates into Firefox](https://blog.mozilla.org/security/2020/11/13/preloading-intermediate-ca-certificates-into-firefox/).
- Certbot: [where the certificates are](https://eff-certbot.readthedocs.io/en/stable/using.html#where-are-my-certificates).

*Run on 29 December 2026 with OpenSSL 3.0.13 on Ubuntu 24.04, in a cloud container, with throwaway certificates on localhost. Not run: the `example.com` commands as written, browsers and Java.*
