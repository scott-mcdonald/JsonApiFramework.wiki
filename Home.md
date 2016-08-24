[JSON API](http://jsonapi.org) is an excellent specification for building hypermedia ([Level 3 REST API](http://martinfowler.com/articles/richardsonMaturityModel.html)) APIs in JSON. Using this standard solves the problem of how to **format** your hypermedia API responses (server) as well as requests for creating, updating, and deleting resources (client) with JSON. Adopting this standard promotes standardized communication protocols between client applications and hypermedia API servers making development and consumption of the hypermedia API effortless.

**JsonApiFramework** is a fast, extensible, and portable **C#/.NET framework** that implements the [JSON API](http://jsonapi.org) 1.0 version of the specification that enables .NET developers to work with JSON API documents at a high level using .NET objects. Therefore the JsonApiFramework helps .NET developers focus on core application functionality rather than on protocol implementation.

## Installing from NuGet

Requires NuGet 2.8 or higher

[Install nuget package](https://docs.nuget.org/consume "Install nuget package") for JsonApiFramework [Client] or JsonApiFramework [Server] depending on whether you are reading and writing JSON API documents client-side or server-side respectively.

> You can install both if needed when applications will have the dual role of both a client and server of JSON API documents in the same application.

#### Shared Service Model Only

| Id | Name | Latest Version |
| --- | --- | --- |
| JsonApiFramework.Core | JsonApiFramework [Core] | 1.0.4-beta |

To install the JsonApiFramework [Core] NuGet package, run the following command in the [Package Manager Console](https://docs.nuget.org/consume/package-manager-console)

> `PM> Install-Package JsonApiFramework.Core -Pre`

### Client-Side

| Id | Name | Latest Version |
| --- | --- |--- |
| JsonApiFramework.Client | JsonApiFramework [Client] | 1.0.4-beta |

To install the JsonApiFramework [Client] nuget package, run the following command in the [Package Manager Console](https://docs.nuget.org/consume/package-manager-console)

> `PM> Install-Package JsonApiFramework.Client -Pre`

### Server-Side

| Id | Name | Latest Version |
| --- | --- |--- |
| JsonApiFramework.Server | JsonApiFramework [Server] | 1.0.4-beta |

To install the JsonApiFramework [Server] nuget package, run the following command in the [Package Manager Console](https://docs.nuget.org/consume/package-manager-console)

> `PM> Install-Package JsonApiFramework.Server -Pre`
