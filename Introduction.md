# Welcome to the ASP.NET core Web API project with JWT (JSON Web Tokens) authentication wiki!

In this project, I will demo the steps required to configure a **ASP.NET core Web API project with JWT (JSON Web Tokens) authentication**. **Authentication** is the process of validating user credentials while **authorization** is the process of checking privileges for a user to access specific modules in an application. 

We will see how to protect an ASP.NET Core Web API application by implementing JWT authentication. We will also see how to use authorization in ASP.NET Core to provide access to various functionality of the application. User credentials will be stored in an SQL server database and we will use Entity framework and Identity framework for database operations.

JSON Web Token (JWT) is an open standard (RFC 7519) that defines a compact and self-contained way for securely transmitting information between parties as a JSON object. This information can be verified and trusted because it is digitally signed. JWTs can be signed using a secret (with the HMAC algorithm) or a public/private key pair using RSA or ECDSA.
 
In its compact form, JSON Web Tokens consist of three parts separated by dots (.), which are:
Header(h)
Payload(p)
Signature(s)
Therefore, a JWT typically looks like the following.
 
**hhhhh.ppppp.sssss**
 

Once JWT authentication is configured at the API level, multiple client applications can consume the authentication (new user registration and Login) and Authorization (Role based access to API endpoints) services from a common API.

This project can also be a part of a multi-project microservices setup, taking care of authentication and authorization for all services.

Let's get started...




