By default, message handlers will handle all messages of a given type. But the messages of types declared as `Routable` will only be handled if they match specific dynamic subscriptions.

## Subscriptions

Use `IBus.Subscribe` to start a new dynamic subscription:
```csharp
bus.Subscribe(Subscription.Matching<DatabaseNodeFailureDetected>(x => x.DatacenterName == "Paris"));
```

Subscriptions are globally activated for the current peer. You cannot configure subscriptions per message handler.

## Message declaration

The message type must be declared with `[Routable]` and the members that are part of the routing key must be identified with `[RoutingPosition]`

```csharp
[ProtoContract, Routable]
public class DatabaseNodeFailureDetected : IEvent
{
    [ProtoMember(1), RoutingPosition(1)]
    public readonly string DatacenterId;

    [ProtoMember(2)]
    public readonly string DatabaseNodeId;

    [ProtoMember(3)]
    public readonly string FailureType;

    public DatabaseNodeFailureDetected(string databaseNodeId, string datacenterId, string failureType)
    {
        DatabaseNodeId = databaseNodeId;
        DatacenterId = datacenterId;
        FailureType = failureType;
    }
}
```

