## Shared Context between Tests
### xUnit.net creates a new instance of the test class for every test that is run

[Constructor and Dispose](https://xunit.net/docs/shared-context#constructor) (shared setup/cleanup code without sharing object instances)

[Class Fixtures](https://xunit.net/docs/shared-context#class-fixture) (shared object instance across tests in a single class)

[Collection Fixtures](https://xunit.net/docs/shared-context#collection-fixture) (shared object instances across multiple test classes)

***

## EF Context via DI

```c#
public class SmtpTests 
{   
    public IConfiguration Configuration { get; private set; }

    public SmtpTests()
    {
            var builder = new ConfigurationBuilder()
                //.SetBasePath(Directory.GetCurrentDirectory())
                .AddJsonFile("conf.json", false, true)
                .AddUserSecrets<ClientContext>();

            Configuration = builder.Build();
    }

    public void Init()
    {
       var connStr = Configuration["testingSettings:baseUrl"];
    
       var services = new ServiceCollection();
    
       // Simple configuration object injection (no IOptions<T>)
       services.AddSingleton(configuration);
       
    
       // configure EF Core DbContext - using the configuration
       services.AddDbContext<KavaDocsContext>(builder =>
       {
           if (string.IsNullOrEmpty(connStr))
               throw new Exception("connection string is empty");
    
           builder.UseSqlServer(connStr, opt =>
           {
               opt.EnableRetryOnFailure();
               opt.CommandTimeout(15);
           });
       });
       
       // has a depedency on DbContext and Configuration
       services.AddTransient<UserBusiness>();
    
       // Build the service provider
       serviceProvider = services.BuildServiceProvider();
       
       // create a userBusiness object with DI    
       userBusiness = serviceProvider.GetRequiredService<UserBusiness>();
    }
}
```

## Assertions
In one test could be more than one Assertion, but it need to test a single behavior of tested method.


***
## Testing Azure Blob Storage using xUnit
[url](https://hjerpbakk.com/blog/2017/06/30/azure-blob-storage-xunit)