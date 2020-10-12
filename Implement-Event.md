to implement Command class

```csharp
using Demo.CustomerManagementAPI.Commands;
using Easy.Messaging;
using System;
using System.Collections.Generic;
using System.Text;

namespace Demo.CustomerManagementAPI.Events
{
    public class CustomerRegistered : Event
    {
        public readonly string CustomerId;
        public readonly string Name;
        public readonly string Email;

        public CustomerRegistered(Guid messageId, string customerId, string name, string emailAddress) : base(messageId)
        {
            CustomerId = customerId;
            Name = name;
            Address = address;
            PostalCode = postalCode;
            City = city;
            TelephoneNumber = telephoneNumber;
            EmailAddress = emailAddress;
        }
    }
}
```