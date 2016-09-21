In this "Hello World" tutorial, you will build a console application that will simulate a hypermedia API server handling of a client GET request for the "Worlds" resource collection.

This tutorial will demonstrate the following:
- Simple service model
- Simple server-side document context
- Building and writing of JSON API documents with the server-side document context 
- Convert JSON API documents to JSON
- Output JSON to the console

*In this tutorial:*

- [Prerequisites](#prerequisites)
- [Create new projects](#create-new-projects)
- [Install JsonApiFramework.Core nuget package](#install-jsonapiframeworkcore-nuget-package)
- [Install JsonApiFramework.Server nuget package](#install-jsonapiframeworkserver-nuget-package)
- [Create your service model](#create-your-service-model)
- [Create your hypermedia API server scaffolding](#create-your-hypermedia-api-server-scaffolding)
- [Create your server-side document context](#create-your-server-side-document-context)
- [Use your server-side document context](#use-your-server-side-document-context)
- [Test your hypermedia API server with browser](#test-your-hypermedia-api-server-with-browser)

> You can view the completed *HelloWorld* tutorial in the [JsonApiFramework.Samples](https://github.com/scott-mcdonald/JsonApiFramework.Samples) repository located in GitHub. 

## Prerequisites ##

The following prerequisites are needed to complete this tutorial:
- Visual Studio 2013 or higher
- Latest version of NuGet Package Manager

## Create a new project ##

- Open Visual Studio 2013
- File ‣ New ‣ Project...
- From the left menu select Templates ‣ Visual C#
- Select the **Console Application** project template
- Ensure you are targeting .NET Framework 4.5 or later
- Name the project *HelloWorld* and click **OK**

## Install JsonApiFramework.Server nuget package ##

To use JsonApiFramework.Server, install the nuget package.

- Tools ‣ NuGet Package Manager ‣ Package Manager Console
- Make sure `nuget.org` is the Package source
- Run `Install-Package JsonApiFramework.Server -Pre`

## Create your service model ##

Now it is time to define your service model for this tutorial.

- Project ‣ Add Class...
- Enter *WorldsServiceModel.cs* as the name and click **OK**
- Replace the contents of the file with the following code

```cs
using System;

using JsonApiFramework;

namespace HelloWorld
{
    public enum SupportLife
    {
        No,
        Yes,
        Unknown
    }

    public class World : IResource
    {
        public Guid Id { get; set; }
        public string Name { get; set; }
        public long? SurfaceArea { get; set; }
        public SupportLife SupportLife { get; set; }
        public bool? HasWater { get; set; }
    }

    public class SolarSystem : IResource
    {
        public Guid Id { get; set; }
        public string Name { get; set; }
    }

    public class Moon : IResource
    {
        public Guid Id { get; set; }
        public string Name { get; set; }
    }
}
```

## Create your document context ##

Now it is time to define your document context for this tutorial. For this tutorial, we are not going to use any conventions and explicitly define all configuration for the respective service model.

- Project ‣ Add Class...
- Enter *WorldsDocumentContext.cs* as the name and click **OK**
- Replace the contents of the file with the following code

```cs
using JsonApiFramework;
using JsonApiFramework.Http;
using JsonApiFramework.Server;
using JsonApiFramework.ServiceModel.Configuration;

namespace HelloWorld
{
    public class WorldsDocumentContext : DocumentContext
    {
        private static readonly UrlBuilderConfiguration UrlBuilderConfiguration = new UrlBuilderConfiguration("http", "api.example.com");

        protected override void OnConfiguring(IDocumentContextOptionsBuilder optionsBuilder)
        {
            base.OnConfiguring(optionsBuilder);

            optionsBuilder.UseUrlBuilderConfiguration(UrlBuilderConfiguration);
        }

        protected override void OnServiceModelCreating(IServiceModelBuilder serviceModelBuilder)
        {
            // World ////////////////////////////////////////////////////////
            var worldConfiguration = serviceModelBuilder.Resource<World>();

            // .. Hypermedia
            worldConfiguration.Hypermedia()
                              .SetApiCollectionPathSegment("worlds");

            // .. ResourceIdentity
            worldConfiguration.ResourceIdentity(x => x.Id)
                              .SetApiType("worlds");

            // .. Attributes
            worldConfiguration.Attribute(x => x.Name)
                              .SetApiPropertyName("name");

            worldConfiguration.Attribute(x => x.SurfaceArea)
                              .SetApiPropertyName("surface-area");

            worldConfiguration.Attribute(x => x.SupportLife)
                              .SetApiPropertyName("support-life");

            worldConfiguration.Attribute(x => x.HasWater)
                              .SetApiPropertyName("has-water");

            // .. Relationships
            worldConfiguration.ToOneRelationship<SolarSystem>(rel: "solar-system");
            worldConfiguration.ToManyRelationship<Moon>(rel: "moons");

            // Solar System /////////////////////////////////////////////////
            var solarSystemConfiguration = serviceModelBuilder.Resource<SolarSystem>();

            // .. Hypermedia
            solarSystemConfiguration.Hypermedia()
                                    .SetApiCollectionPathSegment("solar-systems");

            // .. ResourceIdentity
            solarSystemConfiguration.ResourceIdentity(x => x.Id)
                                    .SetApiType("solar-systems");

            // .. Attributes
            solarSystemConfiguration.Attribute(x => x.Name)
                                    .SetApiPropertyName("name");

            // Moon /////////////////////////////////////////////////////////
            var moonConfiguration = serviceModelBuilder.Resource<Moon>();

            // .. Hypermedia
            moonConfiguration.Hypermedia()
                             .SetApiCollectionPathSegment("moons");

            // .. ResourceIdentity
            moonConfiguration.ResourceIdentity(x => x.Id)
                             .SetApiType("moons");

            // .. Attributes
            moonConfiguration.Attribute(x => x.Name)
                             .SetApiPropertyName("name");
        }
    }
}
```

## Use your document context ##

You can now use your service model and document context to perform JSON API reading/building/writing. For this tutorial we will just build and write a JSON API resource collection document.

- Open Program.cs
- Replace the contents of the file with the following code

```cs
using System;
using System.Collections.Generic;
using System.Diagnostics;

using JsonApiFramework.JsonApi;
using JsonApiFramework.Server;

using Newtonsoft.Json;
using Newtonsoft.Json.Converters;

namespace HelloWorld
{
    class Program
    {
        static void Main(string[] args)
        {
            // Create sample worlds resources.
            var sampleWorlds = GetSampleWorlds();

            // Build JSON API document.
            var document = new WorldsDocumentContext()
                .NewDocument("http://api.example.com/worlds")
                    .Links()
                        .AddUpLink()
                        .AddSelfLink()
                    .LinksEnd()
                    .ResourceCollection(sampleWorlds)
                        // Expose to-one relationship to "solar-system"
                        .Relationships()
                            .Relationship("solar-system")
                                .Links()
                                    .AddRelatedLink()
                                .LinksEnd()
                            .RelationshipEnd()
                        .RelationshipsEnd()

                        // Expose to-many relationship to "moons"
                        .Relationships()
                            .AddRelationship("moons", Keywords.Related) // (shortcut syle)
                        .RelationshipsEnd()

                        .Links()
                            .AddSelfLink()
                        .LinksEnd()

                    .ResourceCollectionEnd()
                .WriteDocument();

            // Convert document to JSON and output to the console.
            var jsonSerializerSettings = new JsonSerializerSettings
                {
                    Formatting = Formatting.Indented,
                    Converters = new List<JsonConverter>{new StringEnumConverter()}
                };
            var json = document.ToJson(jsonSerializerSettings);

            // .. Write to both the console and deubg output tab in Visual Studio.
            Console.WriteLine(json);
            Debug.Print(json);
        }

        static IEnumerable<World> GetSampleWorlds()
        {
            var sampleWorlds = new[]
                {
                    new World
                        {
                            Id = Guid.NewGuid(),
                            Name = "Earth",
                            SurfaceArea = 510072000, // km2
                            SupportLife = SupportLife.Yes,
                            HasWater = true
                        },
                    new World
                        {
                            Id = Guid.NewGuid(),
                            Name = "Mars",
                            SurfaceArea = 144798500, // km2
                            SupportLife = SupportLife.No,
                            HasWater = false
                        },
                    new World
                        {
                            Id = Guid.NewGuid(),
                            Name = "Proxima Centauri b",
                            SurfaceArea = null, // km2
                            SupportLife = SupportLife.Unknown,
                            HasWater = null
                        }
                };
            return sampleWorlds;
        }
    }
}
```

- Debug ‣ Start Without Debugging

You will see something like the following sample JSON printed to the console.

``` json
{
  "links": {
    "up": "http://api.example.com",
    "self": "http://api.example.com/worlds"
  },
  "data": [
    {
      "type": "worlds",
      "id": "f7d1bbc4-c279-4f13-8a14-6b106637e142",
      "attributes": {
        "name": "Earth",
        "surface-area": 510072000,
        "support-life": "Yes",
        "has-water": true
      },
      "relationships": {
        "solar-system": {
          "links": {
            "related": "http://api.example.com/worlds/f7d1bbc4-c279-4f13-8a14-6b106637e142/solar-system"
          }
        },
        "moons": {
          "links": {
            "related": "http://api.example.com/worlds/f7d1bbc4-c279-4f13-8a14-6b106637e142/moons"
          }
        }
      },
      "links": {
        "self": "http://api.example.com/worlds/f7d1bbc4-c279-4f13-8a14-6b106637e142"
      }
    },
    {
      "type": "worlds",
      "id": "92796299-f2fc-402c-90ff-f2f17b3fcd3d",
      "attributes": {
        "name": "Mars",
        "surface-area": 144798500,
        "support-life": "No",
        "has-water": false
      },
      "relationships": {
        "solar-system": {
          "links": {
            "related": "http://api.example.com/worlds/92796299-f2fc-402c-90ff-f2f17b3fcd3d/solar-system"
          }
        },
        "moons": {
          "links": {
            "related": "http://api.example.com/worlds/92796299-f2fc-402c-90ff-f2f17b3fcd3d/moons"
          }
        }
      },
      "links": {
        "self": "http://api.example.com/worlds/92796299-f2fc-402c-90ff-f2f17b3fcd3d"
      }
    },
    {
      "type": "worlds",
      "id": "7bfcbaeb-2bbf-4007-b649-aa16639bbbf8",
      "attributes": {
        "name": "Proxima Centauri b",
        "surface-area": null,
        "support-life": "Unknown",
        "has-water": null
      },
      "relationships": {
        "solar-system": {
          "links": {
            "related": "http://api.example.com/worlds/7bfcbaeb-2bbf-4007-b649-aa16639bbbf8/solar-system"
          }
        },
        "moons": {
          "links": {
            "related": "http://api.example.com/worlds/7bfcbaeb-2bbf-4007-b649-aa16639bbbf8/moons"
          }
        }
      },
      "links": {
        "self": "http://api.example.com/worlds/7bfcbaeb-2bbf-4007-b649-aa16639bbbf8"
      }
    }
  ]
}
```

