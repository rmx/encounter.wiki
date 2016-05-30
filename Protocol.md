# Basics

* HTTP and WebSockets are used as the transport layer
  * HTTP for static assets (html, css, models etc.)
  * WebSocket for full-duplex and time critical communication (game state, chat etc.)


## WebSockets

WebSockets is still a draft, there are multiple incompatible standards. As of 2011-07-18 only Chrome and Safari support WebSockets (draft hixie-76/hybi-00), in Firefox/Opera it has to be explicitly enabled due to security concerns. Latest draft is hybi-10 (published 2011-07-11).


## Packets

Packets sent through the WebSocket are serialized JSON objects.
Each packet MUST contain the following members:

* `opcode` code of the packet, integer constant of the packet type as described below
* `time_sender` local time of the sender, at the time the packet was sent
* `time_receiver` local time of the receiver, copied from the last packet received from the receiver

<table>
  <tr>
    <th>Name</th>
    <th>Client</th>
    <th>Server</th>
    <th>Description</th>
    <th>Layout</th>
  </tr>
  <tr>
    <td>LOGIN</td>
    <td>Yes</td>
    <td>No</td>
    <td>client login</td>
    <td>(email:string, password:string)</td>
  </tr>
  <tr>
    <td>SPAWN</td>
    <td>No</td>
    <td>Yes</td>
    <td>entity with `guid` spawns</td>
    <td>(guid:int)</td>
  </tr>
  <tr>
    <td>DESPAWN</td>
    <td>No</td>
    <td>Yes</td>
    <td>entity with `guid` despawns</td>
    <td>(guid:int)</td>
  </tr>
  <tr>
    <td>MOVE</td>
    <td>Yes</td>
    <td>Yes</td>
    <td>entity with `guid` updates position (x,y)</td>
    <td>(guid:int, x:float, y:float, z:float)</td>
  </tr>
  <tr>
    <td>CAST</td>
    <td>Yes</td>
    <td>No</td>
    <td>entity with `guid` cast spell `spellid` on `target`</td>
    <td>(guid:int, target:int, spellid:int)</td>
  </tr>
  <tr>
    <td>CAST_START</td>
    <td>No</td>
    <td>Yes</td>
    <td>entity with `guid` starts casting spell `spellid` on `target`</td>
    <td>(guid:int, target:int, spellid:int, duration:float)</td>
 </tr>
 <tr>
    <td>CAST_END</td>
    <td>No</td>
    <td>Yes</td>
    <td>entity with `guid` stops casting spell `spellid` on `target`</td>
    <td>(guid:int, target:int, spellid:int)</td>
 </tr>
 <tr>
    <td>DIE</td>
    <td>No</td>
    <td>Yes</td>
    <td>entity with `guid` died</td>
    <td>(guid:int)</td>
 </tr>
 <tr>
    <td>STAT_UPDATE</td>
    <td>No</td>
    <td>Yes</td>
    <td>entity with `guid` has new stats</td>
    <td>(guid:int, [stat:int, value:float])</td>
 </tr>
 <tr>
    <td>DEBUG</td>
    <td>Yes</td>
    <td>Yes</td>
    <td>debug message</td>
    <td>(msg:string)</td>
 </tr>
</table>