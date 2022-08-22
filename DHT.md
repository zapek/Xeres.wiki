Here are some information about the DHT used by Retroshare and Xeres:
- http://www.bittorrent.org/beps/bep_0005.html
- https://en.wikipedia.org/wiki/Kademlia
- https://en.wikipedia.org/wiki/Mainline_DHT

Note: the following explanation is incorrect. Please don't bother reading further and wait until I update it.

Retroshare uses the DHT almost like a Bittorrent client, except there's no torrent to download. Please note that it doesn't use it in a "parasitic" kind of way because it directly participates in the DHT's inner working (storing keys, answering queries) and in doing so, helps maintain it.

The InfoHash is the SHA1 hash of:
- "RS_VERSION_0.5.1"
- the Location Id (aka SSLID, aka Node ID), which is a 16-bytes identifier

This is announced by the client and other peers can then find the IP.

There's a confusion caused by the information in the Retroshare tooltip when overing over the "DHT" status bar which says:

`Retroshare uses Bittorrent's DHT as a proxy for connexions[sic]. It does not "store" your IP in the DHT. Instead the DHT is used by your trusted nodes to reach you while processing standard DHT requests. The status bullet will turn green as soon as Retroshare gets a DHT response from one of your trusted nodes.`

While Retroshare doesn't directly store the IP in the DHT (there's no payload for that in the packet), the receiving end will do so by storing the source IP of the UDP packet. Once you go offline, the keys are short lived though and your IP won't be findable for long.
