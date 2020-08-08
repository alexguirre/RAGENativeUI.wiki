RAGENativeUI provides a wrapper for the scaleform `mp_big_message_freemode`.
The two main classes are `BigMessageThread` and `BigMessageHandler`.

`BigMessageThread` creates a `BigMessageHandler` (`BigMessageThread.MessageInstance` property) and a `GameFiber` that updates the handler.

`BigMessageHandler` provides the methods to show messages.

```csharp
BigMessageThread bigMessage = new BigMessageThread();

// ...

bigMessage.MessageInstance.ShowMissionPassedMessage("The message");
```

[Example](https://github.com/alexguirre/RAGENativeUI/blob/master/Source/Examples/BigMessageExample.cs)

## Messages

```csharp
ShowMissionPassedMessage(string msg, int time)
```

[[/images/big-message/mission-passed-message.png]]

```csharp
ShowColoredShard(string msg, string desc, HudColor textColor, HudColor bgColor, int time)
```

[[/images/big-message/colored-shard.png]]

```csharp
ShowOldMessage(string msg, int time)
```

[[/images/big-message/old-message.png]]

```csharp
ShowSimpleShard(string title, string subtitle, int time)
```

[[/images/big-message/simple-shard.png]]

```csharp
ShowRankupMessage(string msg, string subtitle, int rank, int time)
```

[[/images/big-message/rankup-message.png]]

```csharp
ShowWeaponPurchasedMessage(string bigMessage, string weaponName, WeaponHash weapon, int time)
```

[[/images/big-message/weapon-purchased-message.png]]

```csharp
ShowMpMessageLarge(string msg, int time)
ShowMpMessageLarge(string msg, string subtitle, int time)
```

[[/images/big-message/mp-message-large.png]]
