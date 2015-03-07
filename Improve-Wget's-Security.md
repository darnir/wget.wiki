# Improve Wget's Security

**Brief Explanation:** This project deals with improving Wget's security. It is composed of three smaller sub-projects which may act as milestones for the student:

1. HTTP Strict Transport Policy (HSTS): This HTTP Header extension is described by RFC 6797. It is a way for the server to instruct the client to use HTTPS for certain domains irrespective of what the use requested.
2. HTTP Secure Cookie Management: RFC 6265 states that a server may mark a cookie as "secure", in which case a User-Agent (UA) should send the cookie back to the server if and only if the connection to the server is over a secure transport. Currently, Wget ignores the secure cookie field and always sends all cookies back to the server.
3. FTPS: FTPS is an extention of the FTP protocol over secure SSL/TLS connections. Not to be confused with SFTP which is FTP-like protocol over SSH2. Wget already implements FTP and SSL/TLS separately. This project would require understanding how FTPS works and implementing the required changes in Wget. A good starting point is RFC 2228 and RFC 4217.

**Expected Results:** By the end of the project, Wget should understand the HSTS requests and follow the directives of the local HSTS database. It should also obey the "secure" cookie parameter in HTTP responses. Finally, we should be able to use Wget to download a file via FTP over a secure connection. For HSTS and secure cookie management, the relevant test cases are also expected.

**Knowledge Prerequisites:** A good understanding of C will be required for this project since it deals with some of the deepest portions of Wget's source code. Apart from that, some amount of Python will be helpful for writing the test cases, but it is not mandatory. 