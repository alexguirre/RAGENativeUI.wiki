![big msg](https://m.fuwa.se/qy8zm7.PNG/bigmsg.PNG)

Starting with 1.3 you can easily display messages like these. 
To achieve this you have to create a new BigMessageThread instance:
````
BigMessageThread bigMessage = new BigMessageThread();
````
Then you can call the methods like this:
````
bigMessage.MessageInstance.ShowMissionPassedMessage(string msg, int time = 5000)
````

Methods available:
````
ShowMissionPassedMessage(string msg, int time = 5000)
ShowColoredShard(string msg, string desc, HudColor textColor, HudColor bgColor, int time = 5000)
ShowOldMessage(string msg, int time = 5000)
ShowSimpleShard(string title, string subtitle, int time = 5000)
ShowRankupMessage(string msg, string subtitle, int rank, int time = 5000)
ShowWeaponPurchasedMessage(string bigMessage, string weaponName, WeaponHash weapon, int time = 5000)
ShowMpMessageLarge(string msg, int time = 5000)
ShowCustomShard(string funcName, params object[] paremeters)
````


[Example](https://github.com/alexguirre/RAGENativeUI/blob/master/Example/BigMessageExample.cs)