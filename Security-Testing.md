## Intro

It’s part of our responsibility as ethical developers to ensure that anything we develop is secure and handles client data effectively. Whilst we have tried to implement secure coding practices during our sprints it was not a focus, and therefore, at the third sprint we have performed some automatic security testing to assess our vulnerabilities.
The application we are using to do this is called OWASP ZAP (Open Web Application Security Project Zed Attack Proxy). It’s a free and open-source penetration testing tool that can perform both automatic and manual testing.

## Current Security Measures

Currently, our application has a few key security measures implemented, such as: hashing passwords using the werkzeug.security toolkit prior to storing them in our database, and preventing any file other than a gpx file to be uploaded when making a post.

## Results of Automatic Testing

![security testing 2](https://github.com/uol-feps-soc-comp2913-2324s2-classroom/team-project-team-34/assets/151550138/892d4b43-16c9-4b16-a45a-6e4bb3483511)

Fixing these vulnerabilities are outside the scope of this project with the time we have left, but if were given more time here are a few things we could do to improve our site’s security:
| Vunerability | Solution |
|----|-----|
| Absence of anti-CSRF tokens | Use OWASP CSRFGuard, an anti-CSRF package |
| CSP header not set | Configure the web server to set the Content-Security-Policy header |
| Cross-domain misconfiguration | Remove all cross-origin resource sharing headers |
| Missing anti-clickjacking header | Ensure Content-Security-Policy is set on all webpages |
| Cookie without SameSite attribute | Ensure that SameSite is set to ‘strict’ for all cookies |
| Server leaks version information via “Server” HTTP response header field | Configure the server to supress the server header |
| X-Content-Type-Options header missing | Set X-Content-Type-Options to ‘no sniff’ for all web pages |
| GET for POST | Ensure that only POST is accepted where POST is expected |
| User controllable HTML element attribute | Further manual testing to check if special characters can be injected into user comments and post titles. If it can, further sanitation of user input is required |

Furthermore, thorough manual testing should also be conducted. Once again, this is outside the scope of this project with the time left.

## References

https://www.zaproxy.org/