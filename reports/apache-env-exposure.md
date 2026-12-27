# Apache Sensitive File Exposure - Local Lab

## Overview
This is an educational security testing exercise
performed on my own Kali Linux environment.

## Environment
- Operating System: Kali Linux
- Web Server: Apache 2.4.72
- Testing Tool: curl
- Target: 127.0.0.1 (Localhost)

## Finding
The Apache server initially allowed public access
to a test .env file.

## Initial Test
Request:
GET /bugbounty-lab/admin/.env

Response:
HTTP/1.1 200 OK

## Security Impact
In a real application, exposed environment files
may reveal API keys, database credentials, or
other sensitive configuration data.

## Remediation
Configured Apache with FilesMatch to deny
access to .env files.

## Verification
After applying the configuration:

HTTP/1.1 403 Forbidden

The main website remained accessible:

HTTP/1.1 200 OK

## Conclusion
The local security test was successful.
Access to the test .env file was blocked.

This was a controlled educational lab,
not a vulnerability discovered on a real website.
