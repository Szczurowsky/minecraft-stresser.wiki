# Protection & fixes
## Malformed packets
At this moment (3.09.2021) waterfall and bungeecord malformed packets attacks seems to be viable. Sending lot of malformed packets result with huge lag and during the attacks no one can handshake or join to the server. Didn't test result of attack when being on server.
Known protection is using protected proxy engine.

**Free:**
* Flamecord

**Paid:**

* Guardspigot (tested)

Also lot of paid forks should block this attack but i wouldn't place them here because i didn't test them

## Nullping
Patched in bungeecord in dec 2018

## Big Handshake
Waterfall and bungeecord seems blocked and unjoinable during the attack. When turned from better PC/Server with high bandwith could be killable. Flamecord firewalling IP but uses much higher CPU ammount. GuardHexa stays with very low CPU usage (0.18% when waterfall over 40, flamecord over 100%) propably didnt feel it. Another paid forks could work much better than flamecord or stay with low CPU usage.

## Login spam
Proxies like bungeecord or flamecord seems to be protected against this attack. Paperspigot just getting huge CPU usage and console spam. Could be overkill and lag server.

## Double login
Proxies like bungee throws an IllegalStateException warning. Paperspigot throws an exception.