Basic user info look-up flow:

```
                                                          +---------------+
http://byoung@bigbluehat.com/    +------------------>     |               |
                                                          |               |
                                  GET /                   |               |
                                  Host: bigbluehat.com    |     Server    |
                                  User-Info: byoung       |               |
         +         +                                      |               |
<html>   |  {      |             <------------------+     |               |
...      |    ...  |  triples                             +---------------+
</html>  |  }      |                                                        
         +         +                                                       
```

To do this, HTTP client's would have to convert, non-password containing `userinfo` (as defined in [RFC3986 Section 3.2.1](http://tools.ietf.org/html/rfc3986#section-3.2.1)) into a new, non-Authorization related header (`User-Info` being the working title of the header).

Supporting servers would retrieve information about the user name @ that domain, and return it in the requested format--utilizing HTTP Content Negotiation (aka "conneg") to handle format selection.

### Doing this now...

The [userinfo.me](http://userinfo.me/) site currently explains an available *hack* for "overloading" the `Authentication` header and HTTP Basic base64 encoded `userinfo` strings containing *only* the `username` +/- the trailing `:` (which would normally precede the password `portion` of `userinfo`.

**This is known to be a hack**...but a workable one. It violates a number of RFC's, overloads the word (and header) `Authentication`, and would be used on endpoints (the root URL of a domain) regardless of the inclusion of `WWW-Authenticate` headers being sent in any earlier HTTP requests to the root URL.

Requirements for the hack include:
1. only using this on the root URL of a domain name
2. only supporting `username` or `username:` in the `Authorization: Basic ...` header value
3. only doing this as a fallback and targeting the use of `User-Info` header when available.

Operating inside those requirements allows you to continue support authorization at the root URL of a domain name *and* provide [userinfo.me](http://userinfo.me) responses when requested--via either the *hack* or (ideally) via the `User-Info` (yet-to-be-proposed) HTTP header.