In Vaser, each portal runs its "own" thread.

## Exemple

We have two portals given:
```
-----------------
| ID 1 | Login  |
| ID 2 | System |
-----------------
```
If you send 9 packets from the 'System' portal and a last packet from the 'Login' portal, Vaser processing all packets in the 'System' portal successively. In the 'Login' portal, Vaser processing packet 10 immediately, at the same time as packet 1 from the 'System' portal.
```
Send:
---------------------------------------------------------------------------------
| Login  ||                                                              | pk10 |
| System || pk1  | pk2  | pk3  | pk4  | pk5  | pk6  | pk7  | pk8  | pk9  |      |
---------------------------------------------------------------------------------
Time ->
```
```
Receive:
-------------------------------------------------------------------------
| Login  || pk10 |                                                      |
| System || pk1  | pk2  | pk3  | pk4  | pk5  | pk6  | pk7  | pk8  | pk9 |
-------------------------------------------------------------------------
Time ->      ^ processing
```
Note:
The number of the active threads are controlled by the ThreadPool.
The 'Login' portal has an higher sending priority as the 'System' portal.

Future plans:
Add the ability to set the threadingmodel to Portal-, Link- and Packetbased processing.