By default, message handlers will handle all the messages of a given type. But the messages decorated with the attribute `Routable` will only be handled if they match specific dynamic subscriptions.

## Subscriptions

Use `IBus.Subscribe` to start a new dynamic subscription:
```csharp
// subscribe to all messages with a DatacenterName equals to "Paris"
bus.Subscribe(Subscription.Matching<DatabaseNodeFailureDetected>(x => x.DatacenterName == "Paris"));
```
Subscriptions are globally activated for the current peer. You cannot configure subscriptions per message handler.

## Message declaration

In order to be routed, a message type must be declared as `[Routable]` and the members that are part of the routing key must be identified with `[RoutingPosition]`.

```csharp
[ProtoContract, Routable]
public class DatabaseNodeFailureDetected : IEvent
{
    [ProtoMember(1), RoutingPosition(1)]
    public string DatacenterName;

    [ProtoMember(2), RoutingPosition(2)]
    public string DatabaseNodeId;

    [ProtoMember(3)]
    public string FailureType;
}
```

## Handler declaration

By default, handlers for routable messages are not scanned and must be registered through a call to `Subscribe()`, non-routable message handlers are scanned on startup and don't require a manual operation.

This behavior can be altered through the use of the `SubscriptionModeAttribute`: if one wants to prevent a regular handler from being scanned and enabled at startup, the attribute can be used with the `SubscriptionMode.Manual` setting. Doing so will allow the user to register the handler at will, later in the application lifetime. The `SubscriptionMode.Auto` can be used to make a routed message handler behave as a regular one, listening to all messages regardless of routing keys.

## Routing and subscription keys

Under the hood a **routing key** is associated with every routable message. This is a string composed of the routing members.
```csharp
// associated routing key: "Paris.42"
var message = new DatabaseNodeFailureDetected
{
    DatacenterName = "Paris",
    DatabaseNodeId = "42",
    FailureType = "Unknown,"
};
```

With every subscription is associated a **subscription key**. This key can contain wildcards characters like '*' or '#'.

```csharp
// associated subscription key: "Paris.*"
bus.Subscribe(Subscription.Matching<DatabaseNodeFailureDetected>(x => x.DatacenterName == "Paris"));

// associated subscription key: "*.42"
bus.Subscribe(Subscription.Matching<DatabaseNodeFailureDetected>(x => x.DatabaseNodeId == "42"));

// associated subscription key: "Paris.42"
bus.Subscribe(Subscription.Matching<DatabaseNodeFailureDetected>(x => x.DatacenterName == "Paris" && x.DatabaseNodeId == "42"));

// associated subscription key: "#"
bus.Subscribe(Subscription.Any<DatabaseNodeFailureDetected>());
```

## Performance implications

Dynamic subscriptions are evaluated on the sender side, which means only necessary messages will be sent over the network.

The matching process can hurt the sender performance when there are too many dynamic subscriptions for the same message type. Because routing keys tokens are evaluated in order, you should opt for `Value.*` style subscription instead of `*.Value` when performance is an issue.


