### CustomDependencyInjection Class Documentation

***
Namespace: Nop.Web.Framework.Infrastructure

Summary:
CustomDependencyInjection is a class that inherits from NopStartup, which is part of the NopCommerce framework. It overrides the ConfigureServices method to add custom services to the NopCommerce service collection using dependency injection.

Methods:

IsSubInterface(Type t1, Type t2): A private static method that takes in two Type parameters, t1 and t2, and returns a boolean. This method checks if t2 is assignable from t1 and if t1 is a sub-interface of t2. It is used to filter out types that do not inherit from the ICustomService interface.

ConfigureServices(IServiceCollection services, IConfiguration configuration): An override method that takes in two parameters, services and configuration, and returns void. This method is responsible for adding custom services to the NopCommerce service collection. It first gets all the assemblies that contain the Nop.Services namespace and then filters out the types that inherit from the ICustomService interface. The method then sorts the classes based on the Order property value and adds them to the service collection using the injection type specified in the Inject property. If the ImplementationType property is set to WithInterface, it also adds the related interface to the service collection.

Properties:
None

Usage:
To use this class, create an instance of it and call the ConfigureServices method passing in the services and configuration parameters. This will add the custom services to the NopCommerce service collection.

<pre>
var customDependencyInjection = new CustomDependencyInjection();
customDependencyInjection.ConfigureServices(services, configuration);

</pre>