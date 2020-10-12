using .NET CLI:
```
dotnet add package Easy.Messaging --version 1.0.1
```
or add to package referance

```csharp
<ItemGroup>
    <PackageReference Include="Easy.Messaging" Version="1.0.1" />
</ItemGroup>
```

Add configuration section to your appsettings.json
for publisher

```json
"RabbitMQPublisher": {
    "Host": "rabbitmq",
    "Username": "rabbitmquser",
    "Password": "rabbitmqpass",
    "Exchange": "exchange"
  },
```

for handler
```json
"RabbitMQHandler": {
    "Host": "rabbitmq",
    "Username": "rabbitmquser",
    "Password": "rabbitmqpass",
    "Exchange": "exchange",
    "Queue": "queue",
    "RoutingKey": ""
  },
```
configure services in startup.cs file
```csharp
using System;
using Microsoft.AspNetCore.Builder;
using Microsoft.AspNetCore.Hosting;
using Microsoft.Extensions.Configuration;
using Microsoft.Extensions.DependencyInjection;
using Easy.Messaging;
using Easy.Messaging.Configuration;
namespace Demo.Application.DemoService
{
    public class Startup
    {
        private IConfiguration _configuration;

        public Startup(IConfiguration configuration)
        {
            _configuration = configuration;
        }

        // This method gets called by the runtime. Use this method to add services to the container.
        public void ConfigureServices(IServiceCollection services)
        {
            // add messagepublisher
            services.UseRabbitMQMessagePublisher(_configuration);
            // add messagepublisher
            services.UseRabbitMQMessageHandler(_configuration);
        }
    }
}

```