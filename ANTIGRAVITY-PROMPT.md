# Antigravity Master Prompt – EdBytes Milestone 4

You are helping me complete the EdBytes Cybersecurity Internship Milestone 4: “Read a supplied packet capture”.

## Goal
Create a small, accurate, reviewable evidence folder and short report based ONLY on the official EdBytes starter pack and its supplied synthetic `.pcap` file.

Official resources:
- Starter ZIP: https://api.edbytes.in/api/v1/public/curriculum/TASK-CS-03/starter.zip
- Written guide: https://api.edbytes.in/api/v1/public/curriculum/TASK-CS-03/guide.md

## First inspect; do not guess
1. Inspect the current project folder and locate `official-starter/`.
2. Read `START-HERE.md`, `EXAMPLE-OUTPUT.md`, and `PASS-CHECKLIST.md` if they exist.
3. Locate the exact supplied `.pcap` file and note its filename.
4. If the official starter files or capture are missing, STOP and tell me exactly what I must download/copy. Do not create a fake capture or fabricate packet details.
5. Preserve the official starter files and capture unchanged. Work only in this project’s report/evidence folders.

## Required analysis
1. Use Wireshark to open the supplied synthetic capture. Do not perform a live capture.
2. Apply the display filter `http`. Inspect the relevant packet and identify the HTTP method and request path exactly as shown by Wireshark.
3. Apply the display filter `dns`. Inspect the relevant DNS query and identify the requested training name exactly as shown.
4. For each finding, record the packet number if visible and briefly explain what the field means.
5. Capture two genuine screenshots from Wireshark:
   - `evidence/http-filter.png`: show the `http` filter and the packet details that support the method and path.
   - `evidence/dns-filter.png`: show the `dns` filter and the DNS query name.
6. Do not create screenshots that imitate Wireshark or claim a screenshot exists if it has not been captured. If you cannot capture them, leave a clear TODO and explain how I can capture them.
7. Explain that HTTP fields may be visible in an unencrypted capture, while HTTPS/TLS encrypts application data so the same HTTP method/path generally cannot be read directly from the encrypted payload. DNS visibility depends on the DNS method; traditional DNS may be visible, while encrypted DNS can conceal queries.

## Testing requirement
Use the official task instructions to choose one ordinary case and one relevant boundary/failure case using only the supplied synthetic data or safe dummy data. Do not scan, capture, or inspect third-party traffic.
- Record what was tested, the expected observation, the actual observation, and what changed.
- If the supplied capture does not contain a suitable boundary case, explain that limitation and use a harmless filter/no-match check (for example, a display filter that returns no matching packets), if appropriate.
- Never invent actual results. Mark anything not yet performed as NOT TESTED.

## Deliverables
Create/update:
- `report/packet-capture-report.md` – concise report with objective, tools, HTTP finding, DNS finding, explanation of encryption visibility, testing, learning, and screenshot references.
- `evidence/http-filter.png` – genuine screenshot, or TODO note if not captured.
- `evidence/dns-filter.png` – genuine screenshot, or TODO note if not captured.
- `TESTING.md` – ordinary and boundary/failure test notes with actual results only.
- `README.md` – exact run/review steps and submission checklist.

## Quality and safety rules
- Use only the official synthetic `.pcap` supplied for this exercise.
- Do not capture other people's network traffic or inspect real personal data.
- Do not invent method names, paths, DNS names, packet numbers, screenshots, or test outcomes.
- Do not modify the original capture.
- Keep the report short, readable, and suitable for a mentor to review.
- Follow the official `PASS-CHECKLIST.md`; required work only. Do not add unnecessary backend, database, login, or web application features.
- At the end, list completed items and pending items separately. Do not claim the milestone is complete until both screenshots and all required checks are genuinely done.
