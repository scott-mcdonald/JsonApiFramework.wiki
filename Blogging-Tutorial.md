In this "Blogging" tutorial, you will build a WebApi hypermedia API server handling of client HTTP requests for resources in the "Blogging" domain.

This tutorial will demonstrate the following:
- Service model
    - Majority of configuration will be done with conventions
- Server-side document context
- Building and writing of server-side JSON API documents with server-side document context from blogging data
- Reading of JSON API documents with server-side document context for creating and updating blogging data
- **TBD**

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
    -  Modal *Reference Manager - Blogging.WebService* dialog shows
        -  Ensure Solution ‣ Projects is selected
        -  Select the *Blogging.ServiceModel* checkbox
        -  Click **OK**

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

Now it is time to define your service model resource configurations for this tutorial. Note the conventions coming a little later will configure all the resource metadata except for the relationships between resources.

- Ensure *Blogging.ServiceModel* is selected in the **Solution Explorer**
- Project ‣ Add Class...
- Enter *BlogConfiguration.cs* as the name and click **OK**
- Replace the contents of the file with the following code

```cs
using JsonApiFramework.ServiceModel.Configuration;

namespace Blogging.ServiceModel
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

- Ensure *Blogging.ServiceModel* is selected in the **Solution Explorer**
- Project ‣ Add Class...
- Enter *ArticleConfiguration.cs* as the name and click **OK**
- Replace the contents of the file with the following code

```cs
using JsonApiFramework.ServiceModel.Configuration;

namespace Blogging.ServiceModel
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

- Ensure *Blogging.ServiceModel* is selected in the **Solution Explorer**
- Project ‣ Add Class...
- Enter *CommentConfiguration.cs* as the name and click **OK**
- Replace the contents of the file with the following code

```cs
using JsonApiFramework.ServiceModel.Configuration;

namespace Blogging.ServiceModel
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

- Ensure *Blogging.ServiceModel* is selected in the **Solution Explorer**
- Project ‣ Add Class...
- Enter *PersonConfiguration.cs* as the name and click **OK**
- Replace the contents of the file with the following code

```cs
using JsonApiFramework.ServiceModel.Configuration;

namespace Blogging.ServiceModel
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
- Enter *Configuration.cs* as the name and click **OK**
- Replace the contents of the file with the following code

```cs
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

            conventionSetBuilder.ApiAttributeNamingConventions()
                                .AddStandardMemberNamingConvention();

            conventionSetBuilder.ApiTypeNamingConventions()
                                .AddPluralNamingConvention()
                                .AddStandardMemberNamingConvention();

            conventionSetBuilder.ResourceTypeConventions()
                                .AddPropertyDiscoveryConvention();

            var conventions = conventionSetBuilder.Create();
            return conventions;
        }

        public static IServiceModel CreateServiceModel()
        {
            var serviceModelBuilder = new ServiceModelBuilder();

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

## Create your server-side document context ##

## Use your server-side document context ##

## Test your hypermedia API server with browser ##


