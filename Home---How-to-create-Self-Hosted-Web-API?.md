* Create a Windows Service and Rename the Service1.cs file to your desired name.
* Install the Nuget Package named "Microsoft.AspNet.WebApi.OwinSelfHost"
* Declare a public variable as mentioned below

`HttpSelfHostServer httpSelfHostServer;`

* On the start event of your services, enter the following code

`var config = new HttpSelfHostConfiguration(ConfigurationManager.AppSettings["SelfHostAPIUrl"]);`

`config.Routes.MapHttpRoute(name: "SelfHostAPI",routeTemplate: "{controller}/{action}/{id}",defaults: new { id = RouteParameter.Optional } );`

            `if (httpSelfHostServer == null)
            {
                httpSelfHostServer = new HttpSelfHostServer(config);
                httpSelfHostServer.OpenAsync().Wait();
            }`

* On the close event of your service, enter the following code

`httpSelfHostServer.CloseAsync().Wait();`

You can configure the SelfHostAPIUrl inside the app.config file with the below mentioned configuration

`<appSettings>`
		`<clear/>`
		`<add key ="SelfHostAPIUrl" value ="http://localhost:8080"/>`
	`</appSettings>`

If you wish to build the API within the Windows Service project then Create a controller example, ValuesController and simply create the method you desire. Example

`public class ValuesController : ApiController`

    `{`

        `public string GetString(Int64 id)`

        `{`

            `return "The Id of the given user is " + id;`

        `}`

    `}`

If you wish to utilize the existing web API project then you can invoke the API by referencing the Web API project within the WindowsService Project and then inheriting the parent controller class within the WindowsService Web API Controller. Below is an example

Web API Project Controller Class acting as Parent
`namespace SelfHostedWebAPI.Controllers`

`{`

    `public class KioskController : ApiController`

    `{`

        `public string GetString(Int64 id)`

        `{`

            `return "The Id of the given kiosk is " + id;`

        `}`

    `}`

`}`

Windows Service Project Controller Class acting as Child
`public class MasterController : KioskController`

    `{`

        `public MasterController() { `

        
        `}`

    `}`

