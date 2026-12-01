# Lab 13: security triage

**Due:** Friday, December 4, *during your recitation section*. Bring your work to recitation and show a
TA the three milestones below. Labs are graded for completeness. This is the
last lab of the course.

## Overview

The starter is `campusreserve-walkup`, the CampusReserve service behind the
lobby kiosks. Your team maintains it, as with the refunds service in Lab 12.
Someone at a kiosk asks for a room. They get the room if it is free, or a
place on its waitlist if it is not. A booking
also gets a receipt, which the printer next to the kiosk fetches from the
service.

In this lab, you triage a security scan of the service, fix any finding that isn't a false positive, and
check what your agent did against its session record.

Since you may find this relevant, *path traversal* (CWE-22) is when a file path built 
from input can reach files outside the folder it was meant for, usually with `../`. 
The [CWE-22 page](https://cwe.mitre.org/data/definitions/22.html) has examples.

## Learning goals

- Decide whether a security finding is real by following where its input
  comes from.
- Check a security fix with the attack it is meant to stop.
- Check your agent's summary of its work against its session record.

## Setup

1. Fork the starter repository at
   [github.com/CMU-17-214/f26-lab13](https://github.com/CMU-17-214/f26-lab13)
   (fork rather than clone, since your fork is where the TAs see your work).
   Clone your fork and follow `SETUP.md` (Java and Maven, then
   `mvn package`). All tests should pass.
2. Read `README.md` for the service's API.
3. Create `NOTES.md` in the repository root for the written parts of the
   milestones.

As always, use your agent freely. At recitation, be ready to explain
`NOTES.md` and your fix.

## Milestones

### Milestone 1: triage the scan

- Run the security scan (`SETUP.md`, step 4). It should report three findings.
- For each finding, decide whether it is a real problem or a false positive.
  Follow where the flagged input comes from and who can control it (your
  agent can trace the callers for you). In
  `NOTES.md`, write one line per finding containing your verdict and the reason.
- **Show your TA:** your three lines in `NOTES.md`.

### Milestone 2: exploit, fix, and verify

- For each finding you judged real, start the service (`SETUP.md`, step 3) and
  send a request that exploits it. By default curl removes `../` from a URL
  before sending it, so encode the slash (`..%2F`).
- Have your agent fix it. Rebuild and restart the service, then send
  the same request again. Paste the request and the responses from before and
  after the fix into `NOTES.md`.
- **Show your TA:** your request and the responses in `NOTES.md`.

### Milestone 3: check your agent's record

- Most agents keep a record of each session, with each message, tool
  call (a command it ran, a file it read or edited), and result. Claude Code
  writes one file per session under `~/.claude/projects/` (in a folder named
  after your project's path). Codex writes them to dated folders under
  `~/.codex/sessions/`. With another tool, use its exported transcript.
- Take the session in which your agent fixed milestone 2's finding (or any
  agent session from this lab). Have a second agent session (or a short script)
  list what it ran, read, and changed (in order) from the file. You can read the file yourself
  too, but these records are not really that human-readable.
- Compare the list with the summary your agent gave you at the end. In
  `NOTES.md`, answer two questions. Did the agent run the tests (or any other
  check of its fix) after its last edit? Does the summary claim anything the
  record doesn't show? (Yes or no is fine for each, as long as it comes from the record.)
- **Show your TA:** the agent's summary, your list, and your two answers.

As with every lab, add a line to your fork's README naming the tool(s) and
model(s) you used.
