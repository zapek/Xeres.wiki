See https://blog.joda.org/2012/11/javadoc-coding-standards.html

Example:

```java
/**
 * Sends some items to the remote peer.
 *
 * @param peer the peer
 * @param item the item
 * @return true if successful
 */
public boolean sendItem(Peer peer, Item item)
{
```
If an argument or result can be null, tell so (and why).

Note that since JDK 25, it's possible to use markdown comments. While IDE support is still lacking, we might possibly switch to that.
