# Milestone 4: Packet Capture Analysis

**Student:** [Your name]  
**Tool:** Wireshark  
**Capture:** [Exact official starter filename]  
**Capture type:** Synthetic training capture

## Objective
Inspect the supplied synthetic packet capture and identify the visible HTTP request method/path and DNS query name.

## HTTP observation
- Display filter used: `http`
- Packet number: [Fill from Wireshark]
- Method: [Fill from supplied capture]
- Request path: [Fill from supplied capture]
- Meaning: [Briefly explain what the method and path indicate]
- Screenshot: `../evidence/http-filter.png`

## DNS observation
- Display filter used: `dns`
- Packet number: [Fill from Wireshark]
- Requested training name: [Fill from supplied capture]
- Meaning: [Explain that this is the name requested in the DNS query]
- Screenshot: `../evidence/dns-filter.png`

## Encryption visibility
Unencrypted HTTP may expose request details such as the method and path in a packet capture. HTTPS uses TLS to encrypt application data, so those HTTP details generally cannot be read directly from the encrypted payload. DNS visibility depends on the protocol: traditional DNS queries may be visible, while encrypted DNS methods can conceal query details.

## Testing
See `../TESTING.md`. Include only tests actually performed and their observed results.

## What I learned
[Write 2–3 sentences in your own words about HTTP, DNS, and what encryption changes.]

## Evidence checklist
- [ ] Genuine Wireshark screenshot showing HTTP filter, method, and path.
- [ ] Genuine Wireshark screenshot showing DNS filter and query name.
- [ ] Official checklist reviewed.
- [ ] View-only report/evidence link tested.
