# IT ELECTIVE - SSO Gateway

The SSO Gateway is a centralized authentication system that allows users to
log in once and access registered client applications using a signed JSON Web
Token (JWT).

The Gateway manages users, applications, groups, access levels, and login
activity through a centralized administrator interface.

---

## A. Using the SSO Gateway
For a client application to use the SSO Gateway:
1. Register the application in Admin → Apps.
2. Enter a unique application name.
3. Register the exact Return URL of the client application.
4. Create groups for the application through Admin → Groups.
5. Assign users to the appropriate groups.
6. Configure the client application with the Gateway settings.
7. Redirect users to the Gateway login page.
8. Receive and validate the JWT returned by the Gateway.
Example login URL:
```bash
http://localhost:5099/Auth/Login?returnUrl=<CLIENT_CALLBACK_URL>
```
After successful login, the Gateway redirects the user to:
```bash
<CLIENT_CALLBACK_URL>?token=<JWT>
```
---

## E. Documentation
More detailed documentation is available for developers who want to integrate their applications with the SSO Gateway.

**General Documentation**
- [Architecture](https://github.com/Lycevm-3Alabang/IT_ELECTIVE_SSO_BSIT_31A1/wiki/I.-Setup-&-Overview#b-system-diagram-and-flow)
- [JWT Claims](https://github.com/Lycevm-3Alabang/IT_ELECTIVE_SSO_BSIT_31A1/wiki/I.-Setup-&-Overview#c-claims-structure-with-example-payload)
- [JWT Validation](https://github.com/Lycevm-3Alabang/IT_ELECTIVE_SSO_BSIT_31A1/wiki/IV.-Reference#b-jwt-validation-steps)
- [Client Configuration](https://github.com/Lycevm-3Alabang/IT_ELECTIVE_SSO_BSIT_31A1/wiki/IV.-Reference#a-client-configuration)
- [User Information and Claims](https://github.com/Lycevm-3Alabang/IT_ELECTIVE_SSO_BSIT_31A1/wiki/IV.-Reference#c-user-information-and-claims)
- [Error Codes](https://github.com/Lycevm-3Alabang/IT_ELECTIVE_SSO_BSIT_31A1/wiki/I.-Setup-&-Overview#d-all-error-messages-and-responses)
- [Frequently Asked Questions](https://github.com/Lycevm-3Alabang/IT_ELECTIVE_SSO_BSIT_31A1/wiki/IV.-Reference#d-faq)

**Integration Guides**
- [PHP](https://github.com/Lycevm-3Alabang/IT_ELECTIVE_SSO_BSIT_31A1/wiki/III.-Code-Examples#a-php)
- [React](https://github.com/Lycevm-3Alabang/IT_ELECTIVE_SSO_BSIT_31A1/wiki/III.-Code-Examples#b-react)
- [Node.js / Express](https://github.com/Lycevm-3Alabang/IT_ELECTIVE_SSO_BSIT_31A1/wiki/III.-Code-Examples#c-nodejs--express)
- [ASP.NET Core MVC](https://github.com/Lycevm-3Alabang/IT_ELECTIVE_SSO_BSIT_31A1/wiki/III.-Code-Examples#d-aspnet-core-mvc)

_Each guide contains configuration instructions and working code examples._

---

## F. Important Notes
- Public user registration is disabled.
- User accounts are created by an administrator.
- Only registered and active applications can use the SSO Gateway.
- Return URLs must match the registered URL.
- JWTs are valid for 9 hours.
- Access levels use 0 as the highest level.
- Client applications must validate the JWT before trusting its claims.
