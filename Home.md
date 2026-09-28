# IT ELECTIVE - SSO Gateway

The SSO Gateway is a centralized authentication system that allows users to
log in once and access registered client applications using a signed JSON Web
Token (JWT).

The Gateway manages users, applications, groups, access levels, and login
activity through a centralized administrator interface.

---

## A. System Overview

The system uses:

- ASP.NET Core MVC
- ASP.NET Core Identity
- Entity Framework Core
- SQLite
- JSON Web Tokens (JWT)
- Razor Views

When a user logs in through the SSO Gateway, the system validates the user's
account and the requesting application. If authentication is successful, the
Gateway creates a JWT containing the user's information, groups, and access
levels and redirects the user back to the client application.

---

## B. How to Run the SSO Gateway

**1. Clone the Repository**

Clone the project repository to your computer.

```bash
git clone <repository-url>
```
Then open the project folder.

**2. Open the Solution**
Open: 
```bash
ITELECTIVE_SSO.slnx
```
using Visual Studio or another compatible IDE.

**3. Restore Dependencies**
From the project directory, run: 
```bash
dotnet restore
```

**4. Run the Gateway**
Run the Gateway project:
dotnet run --project Gateway

The development Gateway can normally be accessed through:
```bash
http://localhost:5099
```
or
```bash
https://localhost:7281
```
The exact port may depend on the development configuration.

**5. Open the System**
Open the Gateway URL in your browser.
The administrator can use the Admin area to manage:
- Users
- Tenant Applications
- Groups
- User-Group Assignments
- Audit Logs

---

## C. Default Administrator Account
The system creates a default administrator account during the initial setup.

**Email:**
`admin@ssogateway.local`

**Password:**
`Admin@12345`

---

## D. Using the SSO Gateway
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
