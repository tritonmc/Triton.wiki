It's really easy to get a message in the player's language. Simply do the following:

```java
Triton api = TritonAPI.getInstance();
LanguagePlayer player = api.getPlayerManager().get(uuid);
LanguageManager manager = api.getLanguageManager();
String message = manager.getText(player, messageCode, arguments);
```

JavaDoc references:
* 