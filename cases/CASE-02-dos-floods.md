This search provides an overview of all traffic in the Wednesday dataset by counting the number of flows for each attack label. It shows that DoS Hulk is the most common attack with 231,073 flows, while Heartbleed appears only 11 times. This screenshot establishes the scope of the investigation by confirming that both DoS attacks and the Heartbleed exploit are present. It also demonstrates that DoS attacks generate a much larger volume of traffic, whereas Heartbleed consists of only a few targeted connections.
<img width="1710" height="663" alt="Screenshot 2026-08-01 at 12 02 51 AM" src="https://github.com/user-attachments/assets/92646b16-86e0-4576-a1f6-ee71beb52a34" />

This search measures the average number of packets transmitted per second for each attack. DoS Hulk has the highest packet rate by a large margin (~182,512 packets/s), demonstrating its objective of overwhelming the target server with excessive traffic. This evidence supports the classification of Hulk as an availability attack under MITRE ATT&CK T1498/T1499 (Network/Endpoint Denial of Service).
<img width="1710" height="524" alt="Screenshot 2026-08-01 at 12 13 46 AM" src="https://github.com/user-attachments/assets/b0d370c7-3121-4844-9db7-b7c701031774" />


Image 1 — Slowloris: long-lived, near-empty connections

TCP conversations sorted by Duration (descending), filtered to attacker 172.16.0.1 → web server 192.168.10.50:80. The Slowloris signature is unmistakable: connections held open for ~623–637 seconds while transferring only 502 bytes each (354 B in / 148 B out) across 7–9 packets, at ~4 bits/s. The attacker fans out across many ephemeral source ports (58320, 58324, 58334…), opening dozens of parallel sockets and keeping each alive with periodic partial headers — never completing a request. Low bandwidth, minimal packets, extreme duration: the classic low-and-slow connection-exhaustion pattern.
<img width="1896" height="774" alt="slowloris 1" src="https://github.com/user-attachments/assets/09606af6-f87b-4e0e-af8b-50e52bff0947" />

Image 2 — Slowloris connections alongside other traffic

Same filter, further down the Duration sort. The top rows still show the Slowloris pattern (~332–334 s, ~486–560 bytes, single-digit packets, ~5–8 bits/s). Below the boundary the profile changes sharply — ~221 s / 5–7 kB / 26 packets and then ~82 s / 19–20 kB connections at hundreds of kbps. This transition illustrates how Slowloris's held sockets sit at one extreme of the duration range, with heavier request/flood traffic occupying the shorter-duration, higher-byte rows.
<img width="1888" height="771" alt="slowloris 2" src="https://github.com/user-attachments/assets/699257c1-a4b3-4349-bede-2acad58556e7" />

Image 3 — Flood connections (not Slowloris) for contrast

Same conversation view, showing the ~13 kB / 0.158 s / ~600 kbps connections. This is the opposite of Slowloris: short-lived sockets moving full page responses fast — the flood-family profile (Hulk/GoldenEye). Included as a direct visual contrast: where Slowloris holds a socket for 600+ seconds sending ~500 bytes, these complete in a fraction of a second carrying 13 kB. Same attacker/victim pair, opposite mechanism.
<img width="1896" height="774" alt="slowloris 1" src="https://github.com/user-attachments/assets/2a3f08a1-f594-4f33-9736-55a7e4329e75" />

Image 1 — Slowhttptest: uniform ~116 s held connections

TCP conversations filtered to attacker 172.16.0.1 → web server 192.168.10.50:80 during the Slowhttptest window. The distinguishing feature versus Slowloris is the tightly uniform duration — nearly every connection sits at ~116.7–116.8 seconds, rather than Slowloris's wider 300–637 s spread. Each connection carries only ~400–830 bytes across 2 packets, at ~4 bits/s (B→A), with the attacker fanning out across sequential ephemeral ports (35760, 35822, 35836…). The consistent hold time reflects the tool opening a batch of connections and keeping them all alive for the same fixed interval — same low-and-slow class as Slowloris, but with a distinct, machine-regular fingerprint.
<img width="1894" height="776" alt="slowhttptest 1" src="https://github.com/user-attachments/assets/922e885d-8851-47ab-8f1f-e811e0f57346" />

Image 2 — Slowhttptest: full attack volume (~174k connections)

Same filter, showing the broader conversation set — TCP · 174,836 conversations, all from 172.16.0.1 to 192.168.10.50:80, with durations still clustered at ~116.7 s and per-connection transfers of 5–17 kB across 11–28 packets. This view captures the scale of the attack: rather than a handful of sockets, the tool holds a very large number of concurrent connections open simultaneously, each idle-but-alive, to exhaust the server's connection pool. The combination of high connection count + uniform ~116 s duration + low per-connection throughput is the Slowhttptest signature.
<img width="1900" height="774" alt="slowhttptest 2" src="https://github.com/user-attachments/assets/98ac0765-27ec-457a-8cc5-0cff1edc378f" />

Image — Hulk: high-volume HTTP flood (~174k connections)

TCP conversations filtered to attacker 172.16.0.1 → web server 192.168.10.50:80, sorted by Bytes (descending). The TCP · 174,836 conversation count is the headline — Hulk's power is volume, overwhelming the server with a massive number of near-simultaneous connections. Each connection pulls a full server response (~18–20 kB across 22–37 packets) over ~57–113 seconds, with the server returning 12–17 kB of page data per connection (B→A). Unlike the slow attacks that send almost nothing, Hulk forces the server to do real work on every request — randomized URL query strings and User-Agents (visible in Follow Stream) defeat caching so each request is processed fresh. The result: the web server exhausts resources serving a flood of unique, legitimate-looking requests.
<img width="1900" height="775" alt="Hulk 1" src="https://github.com/user-attachments/assets/77120c0b-0dad-4268-9561-e725b90bb95a" />

Bytes-descending sort surfaces the heaviest connections; the longest-duration rows overlap with GoldenEye's keep-alive reuse — see the GoldenEye Follow Stream evidence.

Image 1 — GoldenEye: randomized request + keep-alive (first request in stream)

Follow TCP Stream of a single connection (tcp.stream 204264) showing GoldenEye's first request. The URL is a randomized junk query string (/?qHd1W3vAY=AClV0CcDPQYFrwFNHrUN&8T2h=...) and the User-Agent is spoofed (Firefox/14.0), with Connection: keep-alive and Cache-Control: no-cache forcing the server to hold the connection open and regenerate a fresh response. The server replies with a full 200 OK and the complete 11,321-byte Apache page — real work performed per request. Note Keep-Alive: 313, an abnormal integer value characteristic of the GoldenEye tool.
<img width="1267" height="1027" alt="GoldenEye 1" src="https://github.com/user-attachments/assets/da60bfe3-70ea-401d-84eb-4fa2552d1c59" />

Image 2 — GoldenEye: connection reuse (second request, same stream)

Same stream (204264), scrolled past the first response. After the full page is returned, a second GET request appears on the same TCP connection (/?7X0=qPXuOCt&nrLFD=...) — this connection reuse is GoldenEye's defining signature and what distinguishes it from Hulk (which opens a new socket per request). The second request carries a different randomized URL, a different spoofed User-Agent (MSIE 7.0 instead of Firefox), different Accept-Charset, and Keep-Alive: 727 — every parameter re-randomized per request to evade signature and rate-based filtering. Multiple randomized requests pipelined over one persistent connection = GoldenEye.
<img width="1271" height="1020" alt="GoldenEye 2" src="https://github.com/user-attachments/assets/bcd3932b-4560-492c-8668-f933f05ac20d" />



