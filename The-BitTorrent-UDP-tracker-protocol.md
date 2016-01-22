## Torrent Trackers: UDP vs. TCP
Using UDP doesn't require the OS to maintain sessions (like TCP); If the host OS (being the torrent tracker) is being overloaded with requests, packets will just drop and client can just re-transmit requests at a later time.

## Security


## Protocol Specification
#### Connect Request
<table>
<tr><th>Offset</th><th>Length</th><th>Name</th><th>Details</th></tr>
<tr><td>0</td><td>8</td><td>connection id</td><td>The value is 0x41727101980 for connection requests; UDPT ignores this.</td></tr>
<tr><td>8</td><td>4</td><td>action</td><td>0 = Connect</td></tr>
<tr><td>12</td><td>4</td><td>transaction id</td><td>A random value, used to identify the response.</td></tr>
</table>

#### Connect Response
<table>
<tr><th>Offset</th><th>Length</th><th>Name</th><th>Details</th></tr>
<tr><td>0</td><td>4</td><td>action</td><td>0; Same as request action.</td></tr>
<tr><td>4</td><td>4</td><td>transaction id</td><td>Same as request transaction id.</td></tr>
<tr><td>8</td><td>8</td><td>connection id</td><td>A server generated ID that should be used with further communication to the tracker</td></tr>
</table>

#### Announce Request

#### Announce Response

#### Scrape Request

#### Scrape Response

#### Error Response

--
The official specification can be found here: http://www.bittorrent.org/beps/bep_0015.html.
