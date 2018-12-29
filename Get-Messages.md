It's really easy to get a message in the player's language. Simply do the following:

```java
Triton api = TritonAPI.getInstance();
LanguagePlayer player = api.getPlayerManager().get(uuid);
LanguageManager manager = api.getLanguageManager();
String message = manager.getText(player, messageCode, arguments);
```

JavaDoc references:
* [Triton](https://triton.rexcantor64.com/javadocs/com/rexcantor64/triton/api/Triton.html)
* [TritonAPI](https://triton.rexcantor64.com/javadocs/com/rexcantor64/triton/api/TritonAPI.html)
* [TritonAPI.getInstance()](https://triton.rexcantor64.com/javadocs/com/rexcantor64/triton/api/TritonAPI.html)
* [PlayerManager](https://triton.rexcantor64.com/javadocs/com/rexcantor64/triton/api/players/PlayerManager.html)
* [Triton#getPlayerManager()](https://triton.rexcantor64.com/javadocs/com/rexcantor64/triton/api/Triton.html#getPlayerManager--)
* [LanguagePlayer](https://triton.rexcantor64.com/javadocs/com/rexcantor64/triton/api/players/LanguagePlayer.html)
* [PlayerManager#get(UUID)](https://triton.rexcantor64.com/javadocs/com/rexcantor64/triton/api/players/PlayerManager.html#get-java.util.UUID-)
* [LanguageManager](https://triton.rexcantor64.com/javadocs/com/rexcantor64/triton/api/language/LanguageManager.html)
* [Triton#getLanguageManager()](https://triton.rexcantor64.com/javadocs/com/rexcantor64/triton/api/Triton.html#getLanguageManager--)
* [LanguageManager#getText(LanguagePlayer, String, Object...)](https://triton.rexcantor64.com/javadocs/com/rexcantor64/triton/api/language/LanguageManager.html#getText-com.rexcantor64.triton.api.players.LanguagePlayer-java.lang.String-java.lang.Object...-)