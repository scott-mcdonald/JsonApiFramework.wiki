In this "Blogging" tutorial, you will build a WebApi hypermedia API server handling of client HTTP requests for resources in the "Blogging" domain.

This tutorial will demonstrate the following:
- Service model
    - Majority of configuration will be done with conventions.
    - Will include a simple *API Entry Point* resource to expose all Blogging resource collections as links.
- Server-side document context
- Building and writing of server-side JSON API documents with server-side document context from blogging data.
- Reading of JSON API documents with server-side document context for creating and updating blogging data.
- Project organization
    - Class library project that contains the service model resources, configurations, and conventions.
    - Web API project that references the service model project.
- Using a browser as a client for GET requests.

> Note: The Web API project development is kept to a minimum just to demonstrate the JsonApiFramework server-side document context with service model. Not production quality code, no separation of controller and service logic, no error handling, etc. 

*In this tutorial:*

- [Prerequisites](#prerequisites)
- [Create new projects](#create-new-projects)
- [Install JsonApiFramwork.Core](#install-jsonapiframeworkcore)
- [Install JsonApiFramwork.Server](#install-jsonapiframeworkserver)
- [Create your service model](#create-your-service-model)
- [Create your hypermedia API server scaffolding](#create-your-hypermedia-api-server-scaffolding)
- [Create your server-side document context](#Create-your-server-side-document-context)
- [Use your server-side document context](#Use-your-server-side-document-context)
- [Test your hypermedia API server with browser](#Test-your-hypermedia-api-server-with-browser)

> You can view the completed *Blogging* tutorial in the [JsonApiFramework.Samples](https://github.com/scott-mcdonald/JsonApiFramework.Samples) repository located in GitHub. 

## Prerequisites ##

The following prerequisites are needed to complete this tutorial:
- Visual Studio 2013 or higher
- Latest version of NuGet Package Manager

## Create new projects ##

- Open Visual Studio 2013
- File ‣ New ‣ Project...
    - From the left menu select Templates ‣ Visual C# ‣ Other Project Types ‣ Visual Studio Solutions
    - Select the **Blank Solution** project template
    - Ensure you are targeting **.NET Framework 4.5** or later
    - Enter *Blogging* as the name and click **OK**
- Ensure *Solution 'Blogging'* is selected in the **Solution Explorer**
- File ‣ Add ‣ New Project...
    - From the left menu select Visual C# ‣ Windows Desktop
    - Select the **Class Library** project template
    - Ensure you are targeting **.NET Framework 4.5** or later
    - Enter *Blogging.ServiceModel* as the name and click **OK**
    - Select the auto-generated *Class1.cs* and remove from project
- Ensure *Solution 'Blogging'* is selected in the **Solution Explorer**
- File ‣ Add ‣ New Project...
    - From the left menu select Visual C# ‣ Web
    - Select the **ASP.NET Web Application** project template
    - Ensure you are targeting **.NET Framework 4.5** or later
    - Enter *Blogging.WebService* as the name and click **OK**
    - Modal *New ASP.NET Project - Blogging.WebService* dialog shows
        - In the "Select a template:"
            - Select the **Empty** template
        - In the "Add folders and core references for:"
            - Select the **Web API** checkbox
        - Make sure any other checkboxes are unselected
        - Click **OK**
- Ensure *Blogging.WebService* is selected in the **Solution Explorer**
- Project ‣ Add Reference...
    - Modal *Reference Manager - Blogging.WebService* dialog shows
        - Ensure Solution ‣ Projects is selected
        - Select the *Blogging.ServiceModel* checkbox
        - Click **OK**

## Install JsonApiFramework.Core ##

You are going to install the JsonApiFramework.Core nuget package into the *Blogging.ServiceModel* class library project.

- Tools ‣ NuGet Package Manager ‣ Package Manager Console
- Make sure `nuget.org` is the Package source
- Make sure `Blogging.ServiceModel` is the Default project
- Run `Install-Package JsonApiFramework.Core -Pre`

## Install JsonApiFramework.Server ##

You are going to install the JsonApiFramework.Server nuget package into the *Blogging.WebService* Web API project.

- Tools ‣ NuGet Package Manager ‣ Package Manager Console
- Make sure `nuget.org` is the Package source
- Make sure `Blogging.WebService` is the Default project
- Run `Install-Package JsonApiFramework.Server -Pre`

## Create your service model ##

Now it is time to define your service model resources for this tutorial.

- Ensure *Blogging.ServiceModel* is selected in the **Solution Explorer**
- Project ‣ Add Class...
- Enter *ApiEntryPoint.cs* as the name and click **OK**
- Replace the contents of the file with the following code

```cs
using JsonApiFramework;

namespace Blogging.ServiceModel
{
    public class ApiEntryPoint : IResource
    {
        public string Id { get; set; }
        public string Message { get; set; }
        public string Version { get; set; }
    }
}
```

- Ensure *Blogging.ServiceModel* is selected in the **Solution Explorer**
- Project ‣ Add Class...
- Enter *Blog.cs* as the name and click **OK**
- Replace the contents of the file with the following code

```cs
using JsonApiFramework;

namespace Blogging.ServiceModel
{
    public class Blog : IResource
    {
        public long BlogId { get; set; }
        public string Name { get; set; }
    }
}
```

- Ensure *Blogging.ServiceModel* is selected in the **Solution Explorer**
- Project ‣ Add Class...
- Enter *Article.cs* as the name and click **OK**
- Replace the contents of the file with the following code

```cs
using JsonApiFramework;

namespace Blogging.ServiceModel
{
    public class Article : IResource
    {
        public long ArticleId { get; set; }
        public string Title { get; set; }
        public string Text { get; set; }
    }
}
```

- Ensure *Blogging.ServiceModel* is selected in the **Solution Explorer**
- Project ‣ Add Class...
- Enter *Comment.cs* as the name and click **OK**
- Replace the contents of the file with the following code

```cs
using JsonApiFramework;

namespace Blogging.ServiceModel
{
    public class Comment : IResource
    {
        public long CommentId { get; set; }
        public string Body { get; set; }
    }
}
```

- Ensure *Blogging.ServiceModel* is selected in the **Solution Explorer**
- Project ‣ Add Class...
- Enter *Person.cs* as the name and click **OK**
- Replace the contents of the file with the following code

```cs
using JsonApiFramework;

namespace Blogging.ServiceModel
{
    public class Person : IResource
    {
        public long PersonId { get; set; }
        public string FirstName { get; set; }
        public string LastName { get; set; }
        public string Twitter { get; set; }
    }
}
```

Now it is time to define your service model resource configurations for this tutorial. Note the conventions coming later will configure all the resource metadata except for the relationships between resources. You are going to put all service model configurations in a *Configurations* folder for organizational purposes.

- Ensure *Blogging.ServiceModel* is selected in the **Solution Explorer**
- Project ‣ New Folder...
- Enter *Configurations* as the name and press **Enter**

You are going to add the actual service model configurations to the *Configurations* folder.

- Ensure *Blogging.ServiceModel ‣ Configurations* is selected in the **Solution Explorer**
- Project ‣ Add Class...
- Enter *ApiEntryPointConfiguration.cs* as the name and click **OK**
- Replace the contents of the file with the following code

```cs
using JsonApiFramework.ServiceModel.Configuration;

namespace Blogging.ServiceModel.Configurations
{
    public class ApiEntryPointConfiguration : ResourceTypeBuilder<ApiEntryPoint>
    {
        public ApiEntryPointConfiguration()
        {
            // ResourceIdentity
            // Explicitly set the JSON API type as "api-entry-point".
            this.ResourceIdentity(x => x.Id)
                .SetApiType("api-entry-point");
        }
    }
}
```

- Ensure *Blogging.ServiceModel ‣ Configurations* is selected in the **Solution Explorer**
- Project ‣ Add Class...
- Enter *BlogConfiguration.cs* as the name and click **OK**
- Replace the contents of the file with the following code

```cs
using JsonApiFramework.ServiceModel.Configuration;

namespace Blogging.ServiceModel.Configurations
{
    public class BlogConfiguration : ResourceTypeBuilder<Blog>
    {
        public BlogConfiguration()
        {
            // Relationships
            this.ToManyRelationship<Article>("articles");
        }
    }
}
```

- Ensure *Blogging.ServiceModel ‣ Configurations* is selected in the **Solution Explorer**
- Project ‣ Add Class...
- Enter *ArticleConfiguration.cs* as the name and click **OK**
- Replace the contents of the file with the following code

```cs
using JsonApiFramework.ServiceModel.Configuration;

namespace Blogging.ServiceModel.Configurations
{
    public class ArticleConfiguration : ResourceTypeBuilder<Article>
    {
        public ArticleConfiguration()
        {
            // Relationships
            this.ToOneRelationship<Person>("author");
            this.ToManyRelationship<Comment>("comments");
        }
    }
}
```

- Ensure *Blogging.ServiceModel ‣ Configurations* is selected in the **Solution Explorer**
- Project ‣ Add Class...
- Enter *CommentConfiguration.cs* as the name and click **OK**
- Replace the contents of the file with the following code

```cs
using JsonApiFramework.ServiceModel.Configuration;

namespace Blogging.ServiceModel.Configurations
{
    public class CommentConfiguration : ResourceTypeBuilder<Comment>
    {
        public CommentConfiguration()
        {
            // Relationships
            this.ToOneRelationship<Person>("author");
        }
    }
}
```

- Ensure *Blogging.ServiceModel ‣ Configurations* is selected in the **Solution Explorer**
- Project ‣ Add Class...
- Enter *PersonConfiguration.cs* as the name and click **OK**
- Replace the contents of the file with the following code

```cs
using JsonApiFramework.ServiceModel.Configuration;

namespace Blogging.ServiceModel.Configurations
{
    public class PersonConfiguration : ResourceTypeBuilder<Person>
    {
        public PersonConfiguration()
        {
            // Relationships
            this.ToManyRelationship<Article>("articles");
            this.ToManyRelationship<Comment>("comments");
        }
    }
}
```

Now it is time to define your conventions and service model factory method for this tutorial.
 
- Ensure *Blogging.ServiceModel* is selected in the **Solution Explorer**
- Project ‣ Add Class...
- Enter *ConfigurationFactory.cs* as the name and click **OK**
- Replace the contents of the file with the following code

```cs
using Blogging.ServiceModel.Configurations;

using JsonApiFramework.ServiceModel;
using JsonApiFramework.ServiceModel.Configuration;
using JsonApiFramework.ServiceModel.Conventions;

namespace Blogging.ServiceModel
{
    public static class ConfigurationFactory
    {
        public static ConventionSet CreateConventions()
        {
            var conventionSetBuilder = new ConventionSetBuilder();

            // Use JSON API standard member naming convention for JSON API resource attributes.
            // For example, FirstName in POCO becomes "first-name" as a JSON API attribute.
            conventionSetBuilder.ApiAttributeNamingConventions()
                                .AddStandardMemberNamingConvention();

            // Use JSON API standard member naming and plurization conventions of the POCO type
            // name as the JSON API type name.
            // For example, Article POCO type becomes "articles" as the JSON API type.
            conventionSetBuilder.ApiTypeNamingConventions()
                                .AddPluralNamingConvention()
                                .AddStandardMemberNamingConvention();

            // Discover all public properties as JSON API resource attributes.
            // For example, FirstName property in POCO becomes an attribute of a JSON API resource.
            conventionSetBuilder.ResourceTypeConventions()
                                .AddPropertyDiscoveryConvention();

            var conventions = conventionSetBuilder.Create();
            return conventions;
        }

        public static IServiceModel CreateServiceModel()
        {
            var serviceModelBuilder = new ServiceModelBuilder();

            serviceModelBuilder.Configurations.Add(new ApiEntryPointConfiguration());
            serviceModelBuilder.Configurations.Add(new ArticleConfiguration());
            serviceModelBuilder.Configurations.Add(new BlogConfiguration());
            serviceModelBuilder.Configurations.Add(new CommentConfiguration());
            serviceModelBuilder.Configurations.Add(new PersonConfiguration());

            var conventions = CreateConventions();
            var serviceModel = serviceModelBuilder.Create(conventions);
            return serviceModel;
        }
    }
}
```

At this point, the shared service model assembly is complete. It contains the service model resources and a factory class to create the conventions and service model object needed by either a *client-side* or *server-side* document context.

## Create your hypermedia API server scaffolding ##

Now it is time to create a minimum Web API infrastructure to demonstrate the blogging hypermedia API realized by a JsonApiFramework server-side document context and service model.

You are first going to modify the default Web API configuration as follows:

- Ensure *Blogging.WebService ‣ App_Start ‣ WebApiConfig.cs* is selected in the **Solution Explorer**
- Replace the contents of the file with the following code which does the following:
    - Remove the XML media type formatter so all responses are returned as JSON.
    - Modify the JSON media type formatter so the JSON returned is easy to read.
    - Modify Web API to support attribute based routing.

```cs
using System.Web.Http;

using Newtonsoft.Json;
using Newtonsoft.Json.Converters;

namespace Blogging.WebService
{
    public static class WebApiConfig
    {
        public static void Register(HttpConfiguration config)
        {
            WebApiConfig.ConfigureFormatters(config);
            WebApiConfig.ConfigureWebApiRouting(config);

            config.EnsureInitialized();
        }

        private static void ConfigureFormatters(HttpConfiguration config)
        {
            // Remove XML formatter.
            // This means when we visit an endpoint from a browser, instead of returning XML, it will return JSON.
            config.Formatters.Remove(config.Formatters.XmlFormatter);

            // Configure JSON formatter.
            var jsonFormatter = config.Formatters.JsonFormatter;

            jsonFormatter.SerializerSettings.Formatting = Formatting.Indented;
            jsonFormatter.SerializerSettings.NullValueHandling = NullValueHandling.Include;
            jsonFormatter.SerializerSettings.Converters.Add(new StringEnumConverter
                {
                    AllowIntegerValues = true
                });
        }

        private static void ConfigureWebApiRouting(HttpConfiguration config)
        {
            // Use attribute based routing.
            config.MapHttpAttributeRoutes();
        }
    }
}
```

You are next going to create all needed Web API controllers to be modified in subsequent steps.

- Ensure *Blogging.WebService ‣ Controllers* is selected in the **Solution Explorer**
- Project ‣ Add New Item...
    - Modal *Add New Item - Blogging.WebService* dialog shows
        - Select Visual C# ‣ Web ‣ Web API in the tree view
        - Select the *Web API Controller Class (v2.1)* in the list view
        - In the "Name:" edit box
            - Enter *ApiEntryPointController.cs*
        - Click **Add**
- Project ‣ Add New Item...
    - Modal *Add New Item - Blogging.WebService* dialog shows
        - Select Visual C# ‣ Web ‣ Web API in the tree view
        - Select the *Web API Controller Class (v2.1)* in the list view
        - In the "Name:" edit box
            - Enter *BlogsController.cs*
        - Click **Add**
- Project ‣ Add New Item...
    - Modal *Add New Item - Blogging.WebService* dialog shows
        - Select Visual C# ‣ Web ‣ Web API in the tree view
        - Select the *Web API Controller Class (v2.1)* in the list view
        - In the "Name:" edit box
            - Enter *ArticlesController.cs*
        - Click **Add**
- Project ‣ Add New Item...
    - Modal *Add New Item - Blogging.WebService* dialog shows
        - Select Visual C# ‣ Web ‣ Web API in the tree view
        - Select the *Web API Controller Class (v2.1)* in the list view
        - In the "Name:" edit box
            - Enter *CommentsController.cs*
        - Click **Add**
- Project ‣ Add New Item...
    - Modal *Add New Item - Blogging.WebService* dialog shows
        - Select Visual C# ‣ Web ‣ Web API in the tree view
        - Select the *Web API Controller Class (v2.1)* in the list view
        - In the "Name:" edit box
            - Enter *PeopleController.cs*
        - Click **Add**

You should now have the following 5 controller classes in the *Blogging.WebService ‣ Controllers* folder in the **Solution Explorer**:

- ApiEntryPointController.cs
- ArticlesController.cs 
- BlogsController.cs 
- CommentsController.cs 
- PeopleController.cs 

## Create your server-side document context ##

Now it is time to define your document context for this tutorial. For this tutorial, we are going to use the conventions and service model defined in the *Blogging.ServiceModel* project. 

- Ensure *Blogging.WebService* is selected in the **Solution Explorer**
- Project ‣ Add Class...
- Enter *BloggingDocumentContext.cs* as the name and click **OK**
- Replace the contents of the file with the following code

```cs
using System.Diagnostics.Contracts;

using Blogging.ServiceModel;

using JsonApiFramework;
using JsonApiFramework.Http;
using JsonApiFramework.JsonApi;
using JsonApiFramework.Server;

namespace Blogging.WebService
{
    public class BloggingDocumentContext : DocumentContext
    {
        #region Constructors
        public BloggingDocumentContext(IUrlBuilderConfiguration urlBuilderConfiguration)
        {
            Contract.Requires(urlBuilderConfiguration != null);

            this.UrlBuilderConfiguration = urlBuilderConfiguration;
        }

        public BloggingDocumentContext(IUrlBuilderConfiguration urlBuilderConfiguration, Document document)
            : base(document)
        {
            Contract.Requires(urlBuilderConfiguration != null);

            this.UrlBuilderConfiguration = urlBuilderConfiguration;
        }
        #endregion

        #region DocumentContext Overrides
        protected override void OnConfiguring(IDocumentContextOptionsBuilder optionsBuilder)
        {
            var conventions = ConfigurationFactory.CreateConventions();
            var serviceModel = ConfigurationFactory.CreateServiceModel();
            var urlBuilderConfiguration = this.UrlBuilderConfiguration;

            optionsBuilder.UseConventionSet(conventions);
            optionsBuilder.UseServiceModel(serviceModel);
            optionsBuilder.UseUrlBuilderConfiguration(urlBuilderConfiguration);
        }
        #endregion

        #region Properties
        private IUrlBuilderConfiguration UrlBuilderConfiguration { get; set; }
        #endregion
    }
}
```

## Use your server-side document context ##

## Test your hypermedia API server with browser ##


