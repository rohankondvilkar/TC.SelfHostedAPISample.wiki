* 1. Create a Windows Service and Rename the Service1.cs file to your desired name.
* 1. Install the Nuget Package named "Microsoft.AspNet.WebApi.OwinSelfHost"
* 1. Declare a public variable as mentioned below
`HttpSelfHostServer httpSelfHostServer;`

On the start event of your services, enter the following code

`var config = new HttpSelfHostConfiguration(ConfigurationManager.AppSettings["SelfHostAPIUrl"]);
            config.Routes.MapHttpRoute(
                name: "SelfHostAPI",
                routeTemplate: "{controller}/{action}/{id}",
                defaults: new { id = RouteParameter.Optional }
                );

            //Example: http://localhost:8080/Values/GetString/5
            if (httpSelfHostServer == null)
            {
                httpSelfHostServer = new HttpSelfHostServer(config);
                httpSelfHostServer.OpenAsync().Wait();
            }`

On the close event of your service, enter the following code

`httpSelfHostServer.CloseAsync().Wait();`