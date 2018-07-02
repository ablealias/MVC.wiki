MVC 5 supports a new type of routing along with traditional routing, called **`attribute routing`**. As the name implies, attribute routing **_uses attributes to define routes_**. Attribute routing gives you more control over the URIs in your web application. The earlier style of routing, called **`convention-based routing`**, is still fully supported. In fact, you can combine both techniques in the same project.<br>
To enable attribute routing, call _**MapMvcAttributeRoutes**_ during configuration.
````
public class RouteConfig
{
    public static void RegisterRoutes(RouteCollection routes)
    {
        routes.IgnoreRoute(“{resource}.axd/{*pathInfo}”);
 
        routes.MapMvcAttributeRoutes();
    }
}
````
<br>
You can also combine attribute routing with convention-based routing.

````
public static void RegisterRoutes(RouteCollection routes)
{
    routes.IgnoreRoute(“{resource}.axd/{*pathInfo}”);
 
    routes.MapMvcAttributeRoutes();
 
    routes.MapRoute(
        name: “Default”,
        url: “{controller}/{action}/{id}”,
        defaults: new { controller = “Home”, action = “Index”, id = UrlParameter.Optional }
    );
}
````

When the route definitions are co-located with the actions, within the same source file rather than being declared on an external configuration class, it can make it easier to reason about the mapping between URIs and actions. for example simple attribute:

````
[Route(“{productId:int}/{productTitle}”)]
public ActionResult Show(int productId) { … }
````