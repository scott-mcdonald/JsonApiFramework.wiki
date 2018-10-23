In this "Blogging" tutorial, you will build a WebApi hypermedia API server handling of client HTTP requests for resources in the "Blogging" domain.

This tutorial will demonstrate the following:
- Service model
    - Majority of configuration will be done with conventions.
    - Ignore "foreign key" attributes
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
- [Install JsonApiFramework.Core nuget package](#install-jsonapiframeworkcore-nuget-package)
- [Install JsonApiFramwork.Server nuget package](#install-jsonapiframeworkserver-nuget-package)
- [Create your service model](#create-your-service-model)
- [Create your hypermedia API server scaffolding](#create-your-hypermedia-api-server-scaffolding)
- [Create your server-side document context](#create-your-server-side-document-context)
- [Use your server-side document context](#use-your-server-side-document-context)
- [Test your hypermedia API server with browser](#test-your-hypermedia-api-server-with-browser)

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

## Install JsonApiFramework.Core nuget package ##

You are going to install the JsonApiFramework.Core nuget package into the *Blogging.ServiceModel* class library project.

- Tools ‣ NuGet Package Manager ‣ Package Manager Console
- Make sure `nuget.org` is the Package source
- Make sure `Blogging.ServiceModel` is the Default project
- Run `Install-Package JsonApiFramework.Core -Pre`

## Install JsonApiFramework.Server nuget package ##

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
        public long BlogId { get; set; }
        public long AuthorId { get; set; }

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
        public long ArticleId { get; set; }
        public long AuthorId { get; set; }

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
            // Configure ApiEntryPoint resource as a "singleton" by not specifiying any identifier property.
            this.ResourceIdentity()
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
            // Attributes to Ignore
            this.Attribute(x => x.BlogId).Ignore();
            this.Attribute(x => x.AuthorId).Ignore();

            // Relationships
            this.ToOneRelationship<Blog>("blog");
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
            // Attributes to Ignore
            this.Attribute(x => x.ArticleId).Ignore();
            this.Attribute(x => x.AuthorId).Ignore();

            // Relationships
            this.ToOneRelationship<Article>("article");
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

using JsonApiFramework.Conventions;
using JsonApiFramework.ServiceModel;
using JsonApiFramework.ServiceModel.Configuration;

namespace Blogging.ServiceModel
{
    public static class ConfigurationFactory
    {
        public static IConventions CreateConventions()
        {
            var conventionsBuilder = new ConventionsBuilder();

            // Use JSON API standard member naming convention for JSON API resource attributes.
            // For example, FirstName in POCO becomes "first-name" as a JSON API attribute.
            conventionsBuilder.ApiAttributeNamingConventions()
                              .AddStandardMemberNamingConvention();

            // Use JSON API standard member naming and plurization conventions of the POCO type
            // name as the JSON API type name.
            // For example, Article POCO type becomes "articles" as the JSON API type.
            conventionsBuilder.ApiTypeNamingConventions()
                              .AddPluralNamingConvention()
                              .AddStandardMemberNamingConvention();

            // Discover all public properties as JSON API resource attributes.
            // For example, FirstName property in POCO becomes an attribute of a JSON API resource.
            conventionsBuilder.ResourceTypeConventions()
                              .AddPropertyDiscoveryConvention();

            var conventions = conventionsBuilder.Create();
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

            // Configure the ApiEntryPoint resource as the "home" document.
            serviceModelBuilder.HomeResource<ApiEntryPoint>();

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

## Create your server-side data access layer ##

Now it is time to define your data access layer for this tutorial. For this tutorial, we are going to abstract all blogging data access with a simple *repository*. When the repository is first created, you shall seed it with random data to have content to work with.

### Install Exceptionless.RandomData nuget package ###

You are going to need to generate random data. Therefore you are going to install the Exceptionless.RandomData nuget package into the *Blogging.WebService* project for seeding purposes.

- Tools ‣ NuGet Package Manager ‣ Package Manager Console
- Make sure `nuget.org` is the Package source
- Make sure `Blogging.WebService` is the Default project
- Run `Install-Package Exceptionless.RandomData`

### Install RandomNameGeneratorLibrary nuget package ###

You are going to need to generate random person first name, last name, and twitter handles. Therefore you are going to install the RandomNameGeneratorLibrary nuget package into the *Blogging.WebService* project for seeding purposes.

- Tools ‣ NuGet Package Manager ‣ Package Manager Console
- Make sure `nuget.org` is the Package source
- Make sure `Blogging.WebService` is the Default project
- Run `Install-Package RandomNameGeneratorLibrary`

### Add blogging repository ###

- Ensure *Blogging.WebService* is selected in the **Solution Explorer**
- Project ‣ Add Class...
- Enter *BloggingRepository.cs* as the name and click **OK**
- Replace the contents of the file with the following code

```cs
using System;
using System.Collections.Generic;
using System.Linq;

using Blogging.ServiceModel;

using Exceptionless;

using RandomNameGeneratorLibrary;

namespace Blogging.WebService
{
    public static class BloggingRepository
    {
        #region Public Methods

        // Collections
        public static IEnumerable<Article> GetArticles()
        { return Articles; }

        public static IEnumerable<Blog> GetBlogs()
        { return Blogs; }

        public static IEnumerable<Comment> GetComments()
        { return Comments; }

        public static IEnumerable<Person> GetPeople()
        { return People; }

        // Object in Collection by Primary Key
        public static Article GetArticle(long articleId)
        {
            var article = Articles.Single(x => x.ArticleId == articleId);
            return article;
        }

        public static Blog GetBlog(long blogId)
        {
            var blog = Blogs.Single(x => x.BlogId == blogId);
            return blog;
        }

        public static Comment GetComment(long commentId)
        {
            var comment = Comments.Single(x => x.CommentId == commentId);
            return comment;
        }

        public static Person GetPerson(long personId)
        {
            var person = People.Single(x => x.PersonId == personId);
            return person;
        }

        // Object to Related Objects by Primary Key
        public static Blog GetArticleToBlog(long articleId)
        {
            var articleToBlogId = Articles.Single(x => x.ArticleId == articleId)
                                          .BlogId;
            var articleToBlog = GetBlog(articleToBlogId);
            return articleToBlog;
        }

        public static IEnumerable<Comment> GetArticleToComments(long articleId)
        {
            var articleToComments = Comments.Where(x => x.ArticleId == articleId)
                                            .ToList();
            return articleToComments;
        }

        public static Person GetArticleToAuthor(long articleId)
        {
            var articleToAuthorId = Articles.Single(x => x.ArticleId == articleId)
                                          .AuthorId;
            var articleToAuthor = GetPerson(articleToAuthorId);
            return articleToAuthor;
        }

        public static IEnumerable<Article> GetBlogToArticles(long blogId)
        {
            var blogToArticles = Articles.Where(x => x.BlogId == blogId)
                                         .ToList();
            return blogToArticles;
        }

        public static Article GetCommentToArticle(long commentId)
        {
            var commentToArticleId = Comments.Single(x => x.CommentId == commentId)
                                             .ArticleId;
            var commentToArticle = GetArticle(commentToArticleId);
            return commentToArticle;
        }

        public static Person GetCommentToAuthor(long commentId)
        {
            var commentToAuthorId = Comments.Single(x => x.CommentId == commentId)
                                            .AuthorId;
            var commentToAuthor = GetPerson(commentToAuthorId);
            return commentToAuthor;
        }

        public static IEnumerable<Article> GetPersonToArticles(long authorId)
        {
            var personToArticles = Articles.Where(x => x.AuthorId == authorId)
                                           .ToList();
            return personToArticles;
        }

        public static IEnumerable<Comment> GetPersonToComments(long authorId)
        {
            var personToComments = Comments.Where(x => x.AuthorId == authorId)
                                           .ToList();
            return personToComments;
        }
        #endregion

        #region Private Properties
        private static List<Blog> Blogs { get; set; }
        private static List<Article> Articles { get; set; }
        private static List<Comment> Comments { get; set; }
        private static List<Person> People { get; set; }
        #endregion

        #region Private Methods
        private static void Seed()
        {
            // Create random blogs.
            var numberOfBlogs = RandomData.GetInt(4, 8);
            for (var i = 1; i <= numberOfBlogs; i++)
            {
                var blog = new Blog
                    {
                        BlogId = i,
                        Name = RandomData.GetTitleWords()
                    };
                Blogs.Add(blog);
            }

            // Create random people.
            var personNameGenerator = new PersonNameGenerator();
            var numberOfPersons = RandomData.GetInt(16, 32);
            for (var i = 1; i <= numberOfPersons; i++)
            {
                var firstName = personNameGenerator.GenerateRandomFirstName();
                var lastName = personNameGenerator.GenerateRandomLastName();
                var twitter = String.Format("@{0}{1}", firstName.First(), lastName).ToLowerInvariant();
                var person = new Person
                    {
                        PersonId = i,
                        FirstName = firstName,
                        LastName = lastName,
                        Twitter = twitter
                    };
                People.Add(person);
            }

            // Create random articles.
            var numberOfArticles = RandomData.GetInt(8, 16);
            for (var i = 1; i <= numberOfArticles; i++)
            {
                var blogId = RandomData.GetLong(1, numberOfBlogs);
                var authorId = RandomData.GetLong(1, numberOfPersons);
                var article = new Article
                    {
                        BlogId = blogId,
                        AuthorId = authorId,
                        ArticleId = i,
                        Title = RandomData.GetTitleWords(),
                        Text = RandomData.GetParagraphs()
                    };
                Articles.Add(article);
            }

            // Create random comments.
            var numberOfComments = RandomData.GetInt(16, 32);
            for (var i = 1; i <= numberOfComments; i++)
            {
                var articleId = RandomData.GetLong(1, numberOfArticles);
                var authorId = RandomData.GetLong(1, numberOfPersons);
                var comment = new Comment
                    {
                        ArticleId = articleId,
                        AuthorId = authorId,
                        CommentId = i,
                        Body = RandomData.GetSentence()
                    };
                Comments.Add(comment);
            }
        }
        #endregion

        #region Static Constructor
        static BloggingRepository()
        {
            Blogs = new List<Blog>();
            Articles = new List<Article>();
            Comments = new List<Comment>();
            People = new List<Person>();

            Seed();
        }
        #endregion
    }
}
```

## Create your server-side document context ##

Now it is time to define your document context for this tutorial. For this tutorial, we are going to use the conventions and service model defined in the *Blogging.ServiceModel* project. 

- Ensure *Blogging.WebService* is selected in the **Solution Explorer**
- Project ‣ Add Class...
- Enter *BloggingDocumentContext.cs* as the name and click **OK**
- Replace the contents of the file with the following code

```cs
using System;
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
        public BloggingDocumentContext(Uri currentRequestUrl)
        {
            Contract.Requires(currentRequestUrl != null);

            var urlBuilderConfiguration = CreateUrlBuilderConfiguration(currentRequestUrl);
            this.UrlBuilderConfiguration = urlBuilderConfiguration;
        }

        public BloggingDocumentContext(Uri currentRequestUrl, Document document)
            : base(document)
        {
            Contract.Requires(currentRequestUrl != null);

            var urlBuilderConfiguration = CreateUrlBuilderConfiguration(currentRequestUrl);
            this.UrlBuilderConfiguration = urlBuilderConfiguration;
        }
        #endregion

        #region DocumentContext Overrides
        protected override void OnConfiguring(IDocumentContextOptionsBuilder optionsBuilder)
        {
            Contract.Requires(optionsBuilder != null);

            var conventions = ConfigurationFactory.CreateConventions();
            var serviceModel = ConfigurationFactory.CreateServiceModel();
            var urlBuilderConfiguration = this.UrlBuilderConfiguration;

            optionsBuilder.UseConventions(conventions);
            optionsBuilder.UseServiceModel(serviceModel);
            optionsBuilder.UseUrlBuilderConfiguration(urlBuilderConfiguration);
        }
        #endregion

        #region Properties
        private IUrlBuilderConfiguration UrlBuilderConfiguration { get; set; }
        #endregion

        #region Methods
        private static UrlBuilderConfiguration CreateUrlBuilderConfiguration(Uri currentRequestUrl)
        {
            Contract.Requires(currentRequestUrl != null);

            var scheme = currentRequestUrl.Scheme;
            var host = currentRequestUrl.Host;
            var port = currentRequestUrl.Port;
            var urlBuilderConfiguration = new UrlBuilderConfiguration(scheme, host, port);
            return urlBuilderConfiguration;
        }
        #endregion
    }
}
```

## Use your server-side document context ##

You can now use use your server-side repository to perform CRUD actions on resources. You can also now use your service model and document context to perform JSON API reading/building/writing. Each ApiController method implementation will follow this pattern of perform some CRUD action with the repository and build a JSON API document of the result with the JsonApiFramework.

> TODO: Currently only supports GET, need to add support for POST, PATCH, and DELETE.

- Open *Blogging.WebService* ‣ *Controllers* ‣ *ApiEntryPointController.cs* in the **Solution Explorer**
- Replace the contents of the file with the following code

```cs
using System;
using System.Web;
using System.Web.Http;

using Blogging.ServiceModel;

using JsonApiFramework.Http;
using JsonApiFramework.JsonApi;
using JsonApiFramework.Server;

namespace Blogging.WebService.Controllers
{
    public class ApiEntryPointController : ApiController
    {
        #region WebApi Methods
        [Route("")]
        public Document GetAsync()
        {
            var apiEntryPoint = new ApiEntryPoint
                {
                    Message = @"Entry point into the Blogging Hypermedia API powered by JsonApiFramework [Server]." + " " +
                              "Implements the JSON API 1.0 specification.",
                    Version = "1.0"
                };

            /////////////////////////////////////////////////////
            // Build JSON API document
            /////////////////////////////////////////////////////
            var currentRequestUrl = HttpContext.Current.Request.Url;

            var scheme = currentRequestUrl.Scheme;
            var host = currentRequestUrl.Host;
            var port = currentRequestUrl.Port;
            var urlBuilderConfiguration = new UrlBuilderConfiguration(scheme, host, port);

            var blogsResourceCollectionLink    = CreateBlogsResourceCollectionLink(urlBuilderConfiguration);
            var articlesResourceCollectionLink = CreateArticlesResourceCollectionUrl(urlBuilderConfiguration);
            var commentsResourceCollectionLink = CreateCommentsResourceCollectionUrl(urlBuilderConfiguration);
            var peopleResourceCollectionLink   = CreatePeopleResourceCollectionUrl(urlBuilderConfiguration);

            using (var documentContext = new BloggingDocumentContext(currentRequestUrl))
                {
                    var document = documentContext
                        .NewDocument(currentRequestUrl)
                            .SetJsonApiVersion(JsonApiVersion.Version10)
                            .Links()
                                .AddSelfLink()
                            .LinksEnd()
                            .Resource(apiEntryPoint)
                                .Links()
                                    .AddLink("blogs",    blogsResourceCollectionLink)
                                    .AddLink("articles", articlesResourceCollectionLink)
                                    .AddLink("comments", commentsResourceCollectionLink)
                                    .AddLink("people",   peopleResourceCollectionLink)
                                .LinksEnd()
                            .ResourceEnd()
                        .WriteDocument();

                    return document;
                }
        }
        #endregion

        #region Private Methods
        private static Link CreateBlogsResourceCollectionLink(UrlBuilderConfiguration urlBuilderConfiguration)
        {
            var blogsResourceCollectionUrl = UrlBuilder.Create(urlBuilderConfiguration)
                                                       .Path("blogs")
                                                       .Build();
            var blogResourceCollectionLink = new Link(blogsResourceCollectionUrl);
            return blogResourceCollectionLink;
        }

        private static Link CreateArticlesResourceCollectionUrl(UrlBuilderConfiguration urlBuilderConfiguration)
        {
            var articlesResourceCollectionUrl = UrlBuilder.Create(urlBuilderConfiguration)
                                                          .Path("articles")
                                                          .Build();
            var articlesResourceCollectionLink = new Link(articlesResourceCollectionUrl);
            return articlesResourceCollectionLink;
        }

        private static Link CreateCommentsResourceCollectionUrl(UrlBuilderConfiguration urlBuilderConfiguration)
        {
            var commentsResourceCollectionUrl = UrlBuilder.Create(urlBuilderConfiguration)
                                                          .Path("comments")
                                                          .Build();
            var commentsResourceCollectionLink = new Link(commentsResourceCollectionUrl);
            return commentsResourceCollectionLink;
        }

        private static Link CreatePeopleResourceCollectionUrl(UrlBuilderConfiguration urlBuilderConfiguration)
        {
            var peopleResourceCollectionUrl = UrlBuilder.Create(urlBuilderConfiguration)
                                                        .Path("people")
                                                        .Build();
            var peopleResourceCollectionLink = new Link(peopleResourceCollectionUrl);
            return peopleResourceCollectionLink;
        }
        #endregion
    }
}
```

- Open *Blogging.WebService* ‣ *Controllers* ‣ *ArticlesController.cs* in the **Solution Explorer**
- Replace the contents of the file with the following code

```cs
using System;
using System.Web;
using System.Web.Http;

using JsonApiFramework.JsonApi;
using JsonApiFramework.Server;

namespace Blogging.WebService.Controllers
{
    public class ArticlesController : ApiController
    {
        #region WebApi Methods
        [Route("articles")]
        public Document GetCollection()
        {
            /////////////////////////////////////////////////////
            // Get all Articles from repository
            /////////////////////////////////////////////////////
            var articles = BloggingRepository.GetArticles();

            /////////////////////////////////////////////////////
            // Build JSON API document
            /////////////////////////////////////////////////////
            var currentRequestUrl = HttpContext.Current.Request.Url;
            using (var documentContext = new BloggingDocumentContext(currentRequestUrl))
            {
                var document = documentContext
                    .NewDocument(currentRequestUrl)
                        .SetJsonApiVersion(JsonApiVersion.Version10)
                        .Links()
                            .AddUpLink()
                            .AddSelfLink()
                        .LinksEnd()
                        .ResourceCollection(articles)
                            .Relationships()
                                .AddRelationship("blog", Keywords.Related)
                                .AddRelationship("author", Keywords.Related)
                                .AddRelationship("comments", Keywords.Related)
                            .RelationshipsEnd()
                            .Links()
                                .AddSelfLink()
                            .LinksEnd()
                        .ResourceCollectionEnd()
                    .WriteDocument();

                return document;
            }
        }

        [Route("articles/{id}")]
        public Document Get(string id)
        {
            /////////////////////////////////////////////////////
            // Get Article by identifier from repository
            /////////////////////////////////////////////////////
            var article = BloggingRepository.GetArticle(Convert.ToInt64(id));

            /////////////////////////////////////////////////////
            // Build JSON API document
            /////////////////////////////////////////////////////
            var currentRequestUrl = HttpContext.Current.Request.Url;
            using (var documentContext = new BloggingDocumentContext(currentRequestUrl))
            {
                var document = documentContext
                    .NewDocument(currentRequestUrl)
                        .SetJsonApiVersion(JsonApiVersion.Version10)
                        .Links()
                            .AddUpLink()
                            .AddSelfLink()
                        .LinksEnd()
                        .Resource(article)
                            .Relationships()
                                .AddRelationship("blog", Keywords.Related)
                                .AddRelationship("author", Keywords.Related)
                                .AddRelationship("comments", Keywords.Related)
                            .RelationshipsEnd()
                            .Links()
                                .AddSelfLink()
                            .LinksEnd()
                        .ResourceEnd()
                    .WriteDocument();

                return document;
            }
        }

        [Route("articles/{id}/blog")]
        public Document GetArticleToBlog(string id)
        {
            /////////////////////////////////////////////////////
            // Get Article to related Blog by Article identifier from repository
            /////////////////////////////////////////////////////
            var articleToBlog = BloggingRepository.GetArticleToBlog(Convert.ToInt64(id));

            /////////////////////////////////////////////////////
            // Build JSON API document
            /////////////////////////////////////////////////////
            var currentRequestUrl = HttpContext.Current.Request.Url;
            using (var documentContext = new BloggingDocumentContext(currentRequestUrl))
            {
                var document = documentContext
                    .NewDocument(currentRequestUrl)
                        .SetJsonApiVersion(JsonApiVersion.Version10)
                        .Links()
                            .AddUpLink()
                            .AddSelfLink()
                        .LinksEnd()
                        .Resource(articleToBlog)
                            .Relationships()
                                .AddRelationship("articles", Keywords.Related)
                            .RelationshipsEnd()
                            .Links()
                                .AddSelfLink()
                            .LinksEnd()
                        .ResourceEnd()
                    .WriteDocument();

                return document;
            }
        }

        [Route("articles/{id}/author")]
        public Document GetArticleToAuthor(string id)
        {
            /////////////////////////////////////////////////////
            // Get Article to related Author by Article identifier from repository
            /////////////////////////////////////////////////////
            var articleToAuthor = BloggingRepository.GetArticleToAuthor(Convert.ToInt64(id));

            /////////////////////////////////////////////////////
            // Build JSON API document
            /////////////////////////////////////////////////////
            var currentRequestUrl = HttpContext.Current.Request.Url;
            using (var documentContext = new BloggingDocumentContext(currentRequestUrl))
            {
                var document = documentContext
                    .NewDocument(currentRequestUrl)
                        .SetJsonApiVersion(JsonApiVersion.Version10)
                        .Links()
                            .AddUpLink()
                            .AddSelfLink()
                        .LinksEnd()
                        .Resource(articleToAuthor)
                            .Relationships()
                                .AddRelationship("articles", Keywords.Related)
                                .AddRelationship("comments", Keywords.Related)
                            .RelationshipsEnd()
                            .Links()
                                .AddSelfLink()
                            .LinksEnd()
                        .ResourceEnd()
                    .WriteDocument();

                return document;
            }
        }

        [Route("articles/{id}/comments")]
        public Document GetArticleToComments(string id)
        {
            /////////////////////////////////////////////////////
            // Get Article to related Comments by Article identifier from repository
            /////////////////////////////////////////////////////
            var articleToComments = BloggingRepository.GetArticleToComments(Convert.ToInt64(id));

            /////////////////////////////////////////////////////
            // Build JSON API document
            /////////////////////////////////////////////////////
            var currentRequestUrl = HttpContext.Current.Request.Url;
            using (var documentContext = new BloggingDocumentContext(currentRequestUrl))
            {
                var document = documentContext
                    .NewDocument(currentRequestUrl)
                        .SetJsonApiVersion(JsonApiVersion.Version10)
                        .Links()
                            .AddUpLink()
                            .AddSelfLink()
                        .LinksEnd()
                        .ResourceCollection(articleToComments)
                            .Relationships()
                                .AddRelationship("article", Keywords.Related)
                                .AddRelationship("author", Keywords.Related)
                            .RelationshipsEnd()
                            .Links()
                                .AddSelfLink()
                            .LinksEnd()
                        .ResourceCollectionEnd()
                    .WriteDocument();

                return document;
            }
        }

        [Route("articles")]
        public Document Post([FromBody]Document inDocument)
        {
            throw new NotImplementedException();
        }

        [Route("articles/{id}")]
        public Document Patch(string id, [FromBody]Document inDocument)
        {
            throw new NotImplementedException();
        }

        [Route("articles/{id}")]
        public void Delete(string id)
        {
            throw new NotImplementedException();
        }
        #endregion
    }
}
```

- Open *Blogging.WebService* ‣ *Controllers* ‣ *BlogsController.cs* in the **Solution Explorer**
- Replace the contents of the file with the following code

```cs
using System;
using System.Web;
using System.Web.Http;

using JsonApiFramework.JsonApi;
using JsonApiFramework.Server;

namespace Blogging.WebService.Controllers
{
    public class BlogsController : ApiController
    {
        #region WebApi Methods
        [Route("blogs")]
        public Document GetCollection()
        {
            /////////////////////////////////////////////////////
            // Get all Blogs from repository
            /////////////////////////////////////////////////////
            var blogs = BloggingRepository.GetBlogs();

            /////////////////////////////////////////////////////
            // Build JSON API document
            /////////////////////////////////////////////////////
            var currentRequestUrl = HttpContext.Current.Request.Url;
            using (var documentContext = new BloggingDocumentContext(currentRequestUrl))
            {
                var document = documentContext
                    .NewDocument(currentRequestUrl)
                        .SetJsonApiVersion(JsonApiVersion.Version10)
                        .Links()
                            .AddUpLink()
                            .AddSelfLink()
                        .LinksEnd()
                        .ResourceCollection(blogs)
                            .Relationships()
                                .AddRelationship("articles", Keywords.Related)
                            .RelationshipsEnd()
                            .Links()
                                .AddSelfLink()
                            .LinksEnd()
                        .ResourceCollectionEnd()
                    .WriteDocument();

                return document;
            }
        }

        [Route("blogs/{id}")]
        public Document Get(string id)
        {
            /////////////////////////////////////////////////////
            // Get Blog by identifier from repository
            /////////////////////////////////////////////////////
            var blog = BloggingRepository.GetBlog(Convert.ToInt64(id));

            /////////////////////////////////////////////////////
            // Build JSON API document
            /////////////////////////////////////////////////////
            var currentRequestUrl = HttpContext.Current.Request.Url;
            using (var documentContext = new BloggingDocumentContext(currentRequestUrl))
            {
                var document = documentContext
                    .NewDocument(currentRequestUrl)
                        .SetJsonApiVersion(JsonApiVersion.Version10)
                        .Links()
                            .AddUpLink()
                            .AddSelfLink()
                        .LinksEnd()
                        .Resource(blog)
                            .Relationships()
                                .AddRelationship("articles", Keywords.Related)
                            .RelationshipsEnd()
                            .Links()
                                .AddSelfLink()
                            .LinksEnd()
                        .ResourceEnd()
                    .WriteDocument();

                return document;
            }
        }

        [Route("blogs/{id}/articles")]
        public Document GetBlogToArticles(string id)
        {
            /////////////////////////////////////////////////////
            // Get Blog to related Articles by Blog identifier from repository
            /////////////////////////////////////////////////////
            var blogToArticles = BloggingRepository.GetBlogToArticles(Convert.ToInt64(id));

            /////////////////////////////////////////////////////
            // Build JSON API document
            /////////////////////////////////////////////////////
            var currentRequestUrl = HttpContext.Current.Request.Url;
            using (var documentContext = new BloggingDocumentContext(currentRequestUrl))
            {
                var document = documentContext
                    .NewDocument(currentRequestUrl)
                        .SetJsonApiVersion(JsonApiVersion.Version10)
                        .Links()
                            .AddUpLink()
                            .AddSelfLink()
                        .LinksEnd()
                        .ResourceCollection(blogToArticles)
                            .Relationships()
                                .AddRelationship("blog", Keywords.Related)
                                .AddRelationship("comments", Keywords.Related)
                            .RelationshipsEnd()
                            .Links()
                                .AddSelfLink()
                            .LinksEnd()
                        .ResourceCollectionEnd()
                    .WriteDocument();

                return document;
            }
        }

        [Route("blogs")]
        public Document Post([FromBody]Document inDocument)
        {
            throw new NotImplementedException();
        }

        [Route("blogs/{id}")]
        public Document Patch(string id, [FromBody]Document inDocument)
        {
            throw new NotImplementedException();
        }

        [Route("blogs/{id}")]
        public void Delete(string id)
        {
            throw new NotImplementedException();
        }
        #endregion
    }
}
```

- Open *Blogging.WebService* ‣ *Controllers* ‣ *CommentsController.cs* in the **Solution Explorer**
- Replace the contents of the file with the following code

```cs
using System;
using System.Web;
using System.Web.Http;

using JsonApiFramework.JsonApi;
using JsonApiFramework.Server;

namespace Blogging.WebService.Controllers
{
    public class CommentsController : ApiController
    {
        #region WebApi Methods
        [Route("comments")]
        public Document GetCollection()
        {
            /////////////////////////////////////////////////////
            // Get all Comments from repository
            /////////////////////////////////////////////////////
            var comments = BloggingRepository.GetComments();

            /////////////////////////////////////////////////////
            // Build JSON API document
            /////////////////////////////////////////////////////
            var currentRequestUrl = HttpContext.Current.Request.Url;
            using (var documentContext = new BloggingDocumentContext(currentRequestUrl))
            {
                var document = documentContext
                    .NewDocument(currentRequestUrl)
                        .SetJsonApiVersion(JsonApiVersion.Version10)
                        .Links()
                            .AddUpLink()
                            .AddSelfLink()
                        .LinksEnd()
                        .ResourceCollection(comments)
                            .Relationships()
                                .AddRelationship("article", Keywords.Related)
                                .AddRelationship("author", Keywords.Related)
                            .RelationshipsEnd()
                            .Links()
                                .AddSelfLink()
                            .LinksEnd()
                        .ResourceCollectionEnd()
                    .WriteDocument();

                return document;
            }
        }

        [Route("comments/{id}")]
        public Document Get(string id)
        {
            /////////////////////////////////////////////////////
            // Get Comment by identifier from repository
            /////////////////////////////////////////////////////
            var comment = BloggingRepository.GetComment(Convert.ToInt64(id));

            /////////////////////////////////////////////////////
            // Build JSON API document
            /////////////////////////////////////////////////////
            var currentRequestUrl = HttpContext.Current.Request.Url;
            using (var documentContext = new BloggingDocumentContext(currentRequestUrl))
            {
                var document = documentContext
                    .NewDocument(currentRequestUrl)
                        .SetJsonApiVersion(JsonApiVersion.Version10)
                        .Links()
                            .AddUpLink()
                            .AddSelfLink()
                        .LinksEnd()
                        .Resource(comment)
                            .Relationships()
                                .AddRelationship("article", Keywords.Related)
                                .AddRelationship("author", Keywords.Related)
                            .RelationshipsEnd()
                            .Links()
                                .AddSelfLink()
                            .LinksEnd()
                        .ResourceEnd()
                    .WriteDocument();

                return document;
            }
        }

        [Route("comments/{id}/article")]
        public Document GetCommentToArticle(string id)
        {
            /////////////////////////////////////////////////////
            // Get Comment to related Article by Comment identifier from repository
            /////////////////////////////////////////////////////
            var commentToArticle = BloggingRepository.GetCommentToArticle(Convert.ToInt64(id));

            /////////////////////////////////////////////////////
            // Build JSON API document
            /////////////////////////////////////////////////////
            var currentRequestUrl = HttpContext.Current.Request.Url;
            using (var documentContext = new BloggingDocumentContext(currentRequestUrl))
            {
                var document = documentContext
                    .NewDocument(currentRequestUrl)
                        .SetJsonApiVersion(JsonApiVersion.Version10)
                        .Links()
                            .AddUpLink()
                            .AddSelfLink()
                        .LinksEnd()
                        .Resource(commentToArticle)
                            .Relationships()
                                .AddRelationship("blog", Keywords.Related)
                                .AddRelationship("author", Keywords.Related)
                                .AddRelationship("comments", Keywords.Related)
                            .RelationshipsEnd()
                            .Links()
                                .AddSelfLink()
                            .LinksEnd()
                        .ResourceEnd()
                    .WriteDocument();

                return document;
            }
        }

        [Route("comments/{id}/author")]
        public Document GetCommentToAuthor(string id)
        {
            /////////////////////////////////////////////////////
            // Get Comment to related Author by Comment identifier from repository
            /////////////////////////////////////////////////////
            var commentToAuthor = BloggingRepository.GetCommentToAuthor(Convert.ToInt64(id));

            /////////////////////////////////////////////////////
            // Build JSON API document
            /////////////////////////////////////////////////////
            var currentRequestUrl = HttpContext.Current.Request.Url;
            using (var documentContext = new BloggingDocumentContext(currentRequestUrl))
            {
                var document = documentContext
                    .NewDocument(currentRequestUrl)
                        .SetJsonApiVersion(JsonApiVersion.Version10)
                        .Links()
                            .AddUpLink()
                            .AddSelfLink()
                        .LinksEnd()
                        .Resource(commentToAuthor)
                            .Relationships()
                                .AddRelationship("articles", Keywords.Related)
                                .AddRelationship("comments", Keywords.Related)
                            .RelationshipsEnd()
                            .Links()
                                .AddSelfLink()
                            .LinksEnd()
                        .ResourceEnd()
                    .WriteDocument();

                return document;
            }
        }

        [Route("comments")]
        public Document Post([FromBody]Document inDocument)
        {
            throw new NotImplementedException();
        }

        [Route("comments/{id}")]
        public Document Patch(string id, [FromBody]Document inDocument)
        {
            throw new NotImplementedException();
        }

        [Route("comments/{id}")]
        public void Delete(string id)
        {
            throw new NotImplementedException();
        }
        #endregion
    }
}
```

- Open *Blogging.WebService* ‣ *Controllers* ‣ *PeopleController.cs* in the **Solution Explorer**
- Replace the contents of the file with the following code

```cs
using System;
using System.Web;
using System.Web.Http;

using JsonApiFramework.JsonApi;
using JsonApiFramework.Server;

namespace Blogging.WebService.Controllers
{
    public class PeopleController : ApiController
    {
        #region WebApi Methods
        [Route("people")]
        public Document GetCollection()
        {
            /////////////////////////////////////////////////////
            // Get all People from repository
            /////////////////////////////////////////////////////
            var people = BloggingRepository.GetPeople();

            /////////////////////////////////////////////////////
            // Build JSON API document
            /////////////////////////////////////////////////////
            var currentRequestUrl = HttpContext.Current.Request.Url;
            using (var documentContext = new BloggingDocumentContext(currentRequestUrl))
            {
                var document = documentContext
                    .NewDocument(currentRequestUrl)
                        .SetJsonApiVersion(JsonApiVersion.Version10)
                        .Links()
                            .AddUpLink()
                            .AddSelfLink()
                        .LinksEnd()
                        .ResourceCollection(people)
                            .Relationships()
                                .AddRelationship("articles", Keywords.Related)
                                .AddRelationship("comments", Keywords.Related)
                            .RelationshipsEnd()
                            .Links()
                                .AddSelfLink()
                            .LinksEnd()
                        .ResourceCollectionEnd()
                    .WriteDocument();

                return document;
            }
        }

        [Route("people/{id}")]
        public Document Get(string id)
        {
            /////////////////////////////////////////////////////
            // Get Person by identifier from repository
            /////////////////////////////////////////////////////
            var person = BloggingRepository.GetPerson(Convert.ToInt64(id));

            /////////////////////////////////////////////////////
            // Build JSON API document
            /////////////////////////////////////////////////////
            var currentRequestUrl = HttpContext.Current.Request.Url;
            using (var documentContext = new BloggingDocumentContext(currentRequestUrl))
            {
                var document = documentContext
                    .NewDocument(currentRequestUrl)
                        .SetJsonApiVersion(JsonApiVersion.Version10)
                        .Links()
                            .AddUpLink()
                            .AddSelfLink()
                        .LinksEnd()
                        .Resource(person)
                            .Relationships()
                                .AddRelationship("articles", Keywords.Related)
                                .AddRelationship("comments", Keywords.Related)
                            .RelationshipsEnd()
                            .Links()
                                .AddSelfLink()
                            .LinksEnd()
                        .ResourceEnd()
                    .WriteDocument();

                return document;
            }
        }

        [Route("people/{id}/articles")]
        public Document GetPersonToArticles(string id)
        {
            /////////////////////////////////////////////////////
            // Get Person to related Articles by Author identifier from repository
            /////////////////////////////////////////////////////
            var personToArticles = BloggingRepository.GetPersonToArticles(Convert.ToInt64(id));

            /////////////////////////////////////////////////////
            // Build JSON API document
            /////////////////////////////////////////////////////
            var currentRequestUrl = HttpContext.Current.Request.Url;
            using (var documentContext = new BloggingDocumentContext(currentRequestUrl))
            {
                var document = documentContext
                    .NewDocument(currentRequestUrl)
                        .SetJsonApiVersion(JsonApiVersion.Version10)
                        .Links()
                            .AddUpLink()
                            .AddSelfLink()
                        .LinksEnd()
                        .ResourceCollection(personToArticles)
                            .Relationships()
                                .AddRelationship("blog", Keywords.Related)
                                .AddRelationship("author", Keywords.Related)
                                .AddRelationship("comments", Keywords.Related)
                            .RelationshipsEnd()
                           .Links()
                                .AddSelfLink()
                            .LinksEnd()
                        .ResourceCollectionEnd()
                    .WriteDocument();

                return document;
            }
        }

        [Route("people/{id}/comments")]
        public Document GetPersonToComments(string id)
        {
            /////////////////////////////////////////////////////
            // Get Person to related Comments by Author identifier from repository
            /////////////////////////////////////////////////////
            var personToComments = BloggingRepository.GetPersonToComments(Convert.ToInt64(id));

            /////////////////////////////////////////////////////
            // Build JSON API document
            /////////////////////////////////////////////////////
            var currentRequestUrl = HttpContext.Current.Request.Url;
            using (var documentContext = new BloggingDocumentContext(currentRequestUrl))
            {
                var document = documentContext
                    .NewDocument(currentRequestUrl)
                        .SetJsonApiVersion(JsonApiVersion.Version10)
                        .Links()
                            .AddUpLink()
                            .AddSelfLink()
                        .LinksEnd()
                        .ResourceCollection(personToComments)
                            .Relationships()
                                .AddRelationship("article", Keywords.Related)
                                .AddRelationship("author", Keywords.Related)
                            .RelationshipsEnd()
                            .Links()
                                .AddSelfLink()
                            .LinksEnd()
                        .ResourceCollectionEnd()
                    .WriteDocument();

                return document;
            }
        }

        [Route("people")]
        public Document Post([FromBody]Document inDocument)
        {
            throw new NotImplementedException();
        }

        [Route("people/{id}")]
        public Document Patch(string id, [FromBody]Document inDocument)
        {
            throw new NotImplementedException();
        }

        [Route("people/{id}")]
        public void Delete(string id)
        {
            throw new NotImplementedException();
        }
        #endregion
    }
}
```

## Test your hypermedia API server with browser ##

Now the Blogging hypermedia API server is realized with the WebApi and JsonApiFramework frameworks. You should now be able to start the web service inside or outside Visual Studio with IIS Express hosting your web service. Once started use a browser to navigate the Blogging hypermedia API server starting with the API entry point at the root.

Recommend you install a JSON viewing extension or add-on for your browser for a better visual representation of the JSON API document. I recommend using the Chrome extension `JSONView` as a slick JSON viewer in the browser.

- Debug ‣ Start Without Debugging

Your browser should now open at the Blogging API entry point where you should see something like the following in your browser

``` json
{
  "jsonapi": {
    "version": "1.0"
  },
  "links": {
    "self": "http://localhost:12000"
  },
  "data": {
    "type": "api-entry-point",
    "attributes": {
      "message": "Entry point into the Blogging Hypermedia API powered by JsonApiFramework [Server]. "
                 "Implements the JSON API 1.0 specification.",
      "version": "1.0"
    },
    "links": {
      "blogs": "http://localhost:12000/blogs",
      "articles": "http://localhost:12000/articles",
      "comments": "http://localhost:12000/comments",
      "people": "http://localhost:12000/people"
    }
  }
}
```

You can now either use the document links, resource links, resource link or resource relationship related links to navigate the Blogging hypermedia API.
