The server side of DEF consists of two main parts: Web UI and Scheduler. Both parts share the same database as the UI is responsible for all planning deploys and all the configuration whereas Scheduler processes planned deploys.

# Scheduler
As scheduler is meant to run all the time and process planned jobs ion certain time, it uses [Hangfire](http://hangfire.io/) to carry out these tasks. In can run as a Windows service as well as inside IIS (either standalone or inside of the UI web application.)

# Web UI application
Web UI appliaction is implemented as an ASP.NET MVC application.
[Glimpse](http://getglimpse.com/) and [ELMAH](https://code.google.com/p/elmah/) are included to make development easier.

Client libraries are downloaded through [Bower](http://bower.io/) as it much widely used than NuGet and is also the recommended way for new ASP.NET projects. Build process uses [Gulp](http://gulpjs.com/) to prepare client side files such as CSS or JavaScript.

## Forms
All forms in the application are made with [ChameleonForms](https://github.com/MRCollective/ChameleonForms).

## NuGet server
Web UI also acts as a NuGet repository for all deploy packages. This is done using [NuGet.Server](https://www.nuget.org/packages/NuGet.Server/) package.

## String resources
All strings displayed to users are found in the Resources project. In the project you'll find StringResources.resx, which is a simple key-value file. If you want to add a new language, simply add a new file named StringResources.CultureCode.resx, where CultureCode is one of [recognised culture codes] (https://arvindlounge.wordpress.com/2009/03/15/list-of-culture-codes/) (eg.: StringResources.cs-CZ.resx for Czech).

In order to use the strings in the application, you need to import the Baud.Deployment.Resources namespace, then you simply use StringResources.YourStringKey (eg.: StringResources.AddNewServer). For now, the application determines the language to use according to your OS settings. If it doesn't find a proper language file, it then defaults to English.

# Shared business logic
Both, Web UI and Scheduler use the same business logic as long as the logic is not specific for their respective purpose (web UI, scheduled task execution.)

Logic resides mainly in three types of objects:

#### Providers
Providers are simple services that provide simple, usually infrastructure, functions.

_Example: CurrentUserProvider, AgentAdapterProvider_

#### Repositories
Repositories provide simple business actions inside a specific area, usually related to data storage. Repositories are covered by `Unit of work` objects that are responsible for persisting changes caused by repositories.

_Example: UsersRepository, InstallationsRepository_

#### Services
When a complicated business logic needs to be carried out or the process requires conduction of several other services, repositories, or providers, it shall be done inside a service.

_Example: AgentDeployService, SecurityService_

## Dependency injection
All objects are composed together using dependecy injection container [Unity](https://unity.codeplex.com/)

## Data access
Relational database is used as data storage. It is accessed using Entity Framework 6 Code First. EF DbContext is encapsulated inside a _Unit of work_ object that provides the Context to its repositories.

# Database
The application automatically creates its database as specified in `web.config` file. However, a database created in this way will be completely empty.

If you want to seed some initial data, you have to run database migrations manually. To do so, follow these steps:

1. Open _Package Manager Console_ window in Visual Studio
1. Set the _Default project_ to `Database`
1. Run following commands: 
  * `Update-Database -ConfigurationTypeName SecurityConfiguration`
  * `Update-Database -ConfigurationTypeName DeploymentConfiguration`

_Note: Since the migrations use connection string from `Database\app.config`, make sure the connection string matches the one in `Web\web.config`._

The same actions work if you already have database created but want to update its structure (`-f` switch might be needed with the `Update-Database` commands.)