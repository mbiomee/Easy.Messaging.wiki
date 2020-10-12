using .NET CLI:
```
dotnet add package Easy.Messaging --version 1.0.1
```
or add to package referance

```
<ItemGroup>
<PackageReference Include="Easy.Messaging" Version="1.0.1" />
</ItemGroup>
```

Add configuration section to your appsettings.json
for publisher

```
"RabbitMQPublisher": {
    "Host": "rabbitmq",
    "Username": "rabbitmquser",
    "Password": "rabbitmqpass",
    "Exchange": "exchange"
  },
```

for handler
```
"RabbitMQHandler": {
    "Host": "rabbitmq",
    "Username": "rabbitmquser",
    "Password": "rabbitmqpass",
    "Exchange": "exchange",
    "Queue": "queue",
    "RoutingKey": ""
  },
```
