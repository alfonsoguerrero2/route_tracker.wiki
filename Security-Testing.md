## Intro

It’s part of our responsibility as ethical developers to ensure that anything we develop is secure and handles client data effectively. Whilst we have tried to implement secure coding practices during our sprints, it was not a focus and therefore now at the third sprint we have performed some automatic security testing to assess our vulnerabilities.
The application we are using to do this is called OWASP ZAP (Open Web Application Security Project Zed Attack Proxy). It’s a free and open-source penetration testing tool that can perform both automatic and manual testing.

## Current Security Measures

Currently, our application has a few key security measures implemented, such as: hashing passwords using the werkzeug.security toolkit prior to storing them in our database, and preventing any file other than a gpx file to be uploaded when making a post.

## Results of Automatic Testing

![security testing 2](https://github.com/uol-feps-soc-comp2913-2324s2-classroom/team-project-team-34/assets/151550138/892d4b43-16c9-4b16-a45a-6e4bb3483511)

Fixing these vulnerabilities are outside the scope of this project with the time we have left, but if were given more time here are a few things we could do to improve our site’s security:
| Vunerability | Solution |
|----|-----|
| | |
| | |
| | |
| | |