This search provides an overview of all traffic in the Wednesday dataset by counting the number of flows for each attack label. It shows that DoS Hulk is the most common attack with 231,073 flows, while Heartbleed appears only 11 times. This screenshot establishes the scope of the investigation by confirming that both DoS attacks and the Heartbleed exploit are present. It also demonstrates that DoS attacks generate a much larger volume of traffic, whereas Heartbleed consists of only a few targeted connections.
<img width="1710" height="663" alt="Screenshot 2026-08-01 at 12 02 51 AM" src="https://github.com/user-attachments/assets/92646b16-86e0-4576-a1f6-ee71beb52a34" />

This search compares the average duration of network flows for each attack type. Heartbleed has the longest average flow duration (about 110 million), which is significantly higher than the DoS attacks. This indicates that Heartbleed maintains longer-lived connections while exploiting the vulnerable server, making its network behavior very different from traffic flooding attacks.
<img width="1710" height="551" alt="Screenshot 2026-08-01 at 12 13 25 AM" src="https://github.com/user-attachments/assets/a08b7f31-461e-4cf5-a64e-4e57bd434511" />

This search compares the average number of packets sent from the client to the server (forward) and from the server back to the client (backward). Most DoS attacks average only 5–6 forward packets per flow, while Heartbleed averages over 2,500 forward packets and nearly 1,900 backward packets. This unusually large exchange of packets reflects the exploit's extended communication with the server rather than simple flooding behavior.
<img width="1710" height="559" alt="Screenshot 2026-08-01 at 12 14 11 AM" src="https://github.com/user-attachments/assets/1199180d-f472-473d-b15b-be20fce04573" />

This search identifies the largest packet observed for each attack type. Heartbleed reaches a maximum packet length of 17,376 bytes, considerably larger than the DoS attacks. Larger packets are consistent with the behavior of the Heartbleed vulnerability, where the attacker can receive unexpectedly large amounts of server memory in response to crafted requests. This distinguishes Heartbleed from the smaller, repetitive packets used in DoS attacks.
<img width="1709" height="491" alt="Screenshot 2026-08-01 at 12 14 43 AM" src="https://github.com/user-attachments/assets/709d8ffd-04c8-41aa-a831-66a4e0dcd9fe" />

**Heartbleed Port 444**

Heartbleed: request/response size asymmetry

Packets filtered with ip.addr == 192.168.10.51 && tcp.port == 444 && tls.heartbeat_message, isolating the abused TLS heartbeats on the Heartbleed target. The signature is visible directly in the Length column: attacker heartbeat requests (172.16.0.1 → 192.168.10.51) are a constant 132 bytes, while the server responses (192.168.10.51 → 172.16.0.1) return 4410, 5858, 7306, 8754, 10202 bytes — 30–75× larger than the request. A legitimate heartbeat echoes back the same payload it received; here the oversized responses are chunks of the server's own process memory. The tight request→response cadence repeating across 14:12:20–14:12:30+ shows the exploit running in a loop to scrape memory continuously.
<img width="1907" height="994" alt="heartbleed 1" src="https://github.com/user-attachments/assets/5b49fb64-93ed-499f-ae07-acb5bf772d70" />

Heartbleed: TLS record detail confirming the leak

Same filter, drilled into one server response frame (4410 bytes on wire, reassembled from 5 TCP segments totaling 16,413 bytes). The Transport Layer Security detail pane confirms the exploit: Content Type: Heartbeat (24), TLS 1.2, with a declared Length: 16408 — the server was tricked into returning a 16 KB heartbeat payload in response to a tiny request. Src Port: 444 confirms this is the server (192.168.10.51) leaking data back to the attacker. The right-hand hex pane is the leaked memory; it's TLS-encrypted so not plaintext here, but the oversized declared length and multi-segment reassembly are unambiguous Heartbleed evidence.
<img width="1894" height="964" alt="heartbleed 2" src="https://github.com/user-attachments/assets/1c66ace3-d2f4-4932-8327-143ffbee5c34" />

Heartbleed: TLS heartbeat record close-up

Close-up of the TLS record layer for the leaking heartbeat response. Content Type: Heartbeat (24), Version: TLS 1.2 (0x0303), Length: 16408, reassembled from 5 TCP segments (16,413 bytes). This is the core proof of CVE-2014-0160: a single malformed heartbeat request causes the server to disclose ~16 KB of adjacent memory per response — far beyond the few bytes a normal heartbeat would carry.
<img width="944" height="375" alt="heartbleed 3" src="https://github.com/user-attachments/assets/986872e4-930d-48c5-825b-933d0c42614e" />
