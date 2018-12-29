Why is it useful? LanguagePlayer is an object that stores the player language.

How to get it?  
Here is an example code

```java
Triton triton = TritonAPI.getInstance();
PlayerManager playerManager = triton.getPlayerManager();
LanguagePlayer lp = playerManager.get(uuid);
```
JavaDoc references:
* [Triton](https://triton.rexcantor64.com/javadocs/com/rexcantor64/triton/api/Triton.html)
* [TritonAPI](https://triton.rexcantor64.com/javadocs/com/rexcantor64/triton/api/TritonAPI.html)
* [TritonAPI.getInstance()](https://triton.rexcantor64.com/javadocs/com/rexcantor64/triton/api/TritonAPI.html)
* [PlayerManager](https://triton.rexcantor64.com/javadocs/com/rexcantor64/triton/api/players/PlayerManager.html)
* [Triton#getPlayerManager()](https://triton.rexcantor64.com/javadocs/com/rexcantor64/triton/api/Triton.html#getPlayerManager--)
* [LanguagePlayer](https://triton.rexcantor64.com/javadocs/com/rexcantor64/triton/api/players/LanguagePlayer.html)
* [PlayerManager#get(UUID)](https://triton.rexcantor64.com/javadocs/com/rexcantor64/triton/api/players/PlayerManager.html#get-java.util.UUID-)

To get the Player's language, simply use [`lp.getLang()`](https://triton.rexcantor64.com/javadocs/com/rexcantor64/triton/api/players/LanguagePlayer.html#getLang--).