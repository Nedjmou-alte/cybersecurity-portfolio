# HTTP Security Headers - Local Lab

## Objective

Learn how to inspect HTTP security headers on a locally hosted Apache web server.

## Environment

- Operating System: Kali Linux
- Web Server: Apache
- Testing Tool: cURL
- Target: 127.0.0.1

## Methodology

1. Send an HTTP request to the local Apache server.
2. Inspect the response headers.
3. Identify missing security headers.
4. Review the security implications.
5. Apply appropriate security improvements.
6. Verify the results.

## Results

The initial HTTP response did not include the three security headers.

After enabling Apache mod_headers and applying the security configuration, the following headers were successfully verified using curl:

- X-Content-Type-Options: nosniff
- X-Frame-Options: SAMEORIGIN
- Referrer-Policy: strict-origin-when-cross-origin

The server returned HTTP 200 OK.

## Conclusion

This lab is intended to develop practical knowledge of HTTP security headers and Apache web server hardening.

## Authorization

Testing is performed only on my own local lab environment.
