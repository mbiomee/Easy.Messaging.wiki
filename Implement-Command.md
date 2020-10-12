to implement Command class
```csharp
using Easy.Messaging;
using System;

namespace Demo.CustomerManagementAPI.Commands
{
    public class RegisterCustomer : Command
    {
        public readonly string CustomerId;
        public readonly string Name;
        public readonly string Email;

        public RegisterCustomer(Guid messageId, string customerId, string name, string email) : base(messageId)
        {
            CustomerId = customerId;
            Name = name;
            Email = email;
        }
    }
}
```