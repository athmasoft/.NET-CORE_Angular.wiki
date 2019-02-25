Creating an Angular 7 App With ASP.NET Core: A Step-by-Step Guide
> creating Angular 7 applications with ASP.NET Core SPA temp*late.
For Updating CLI Version,
  > npm i -g @angular/cli
Once CORE is installed try to change the clientApp with the below command,
  > ng new ClientApp (It will be created with latest version of Angular)

Now we are set to use the Angular Site  
What error I got when I compiled,

> An unhandled exception occurred while processing the request.

Microsoft.AspNetCore.SpaServices.Extensions.Util.TaskTimeoutExtensions.WithTimeout<T>(Task<T> task, TimeSpan timeoutDelay, string message)
Microsoft.AspNetCore.SpaServices.Extensions.Proxy.SpaProxy.PerformProxyRequest(HttpContext context, HttpClient httpClient, Task<Uri> baseUriTask, CancellationToken applicationStoppingToken, bool proxy404s)
Microsoft.AspNetCore.Builder.SpaProxyingExtensions+<>c__DisplayClass2_0+<<UseProxyToSpaDevelopmentServer>b__0>d.MoveNext()
Microsoft.AspNetCore.Routing.EndpointMiddleware.Invoke(HttpContext httpContext)
Microsoft.AspNetCore.Routing.EndpointRoutingMiddleware.Invoke(HttpContext httpContext)
Microsoft.AspNetCore.StaticFiles.StaticFileMiddleware.Invoke(HttpContext context)
Microsoft.AspNetCore.Diagnostics.DeveloperExceptionPageMiddleware.Invoke(HttpContext context)

Want to fix it 
We have to directly run from the src/app/.html files and it will hopefully run fine as it ran for me successfully.
For running it through localhost follow the below steps,

Trying out from the below link,
https://docs.microsoft.com/en-us/aspnet/core/client-side/spa/angular?view=aspnetcore-2.2&tabs=netcore-cli

>>


