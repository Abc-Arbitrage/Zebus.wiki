An event is sent by a peer to notify everyone who is interested that something happened. The convention here is to use a past tense verb (ex: `MyBusinessObjectWasSaved`, `AlertTriggered`...).

An event can be sent using the `void Publish(IEvent message)` method, it can be received by as many peers as needed.