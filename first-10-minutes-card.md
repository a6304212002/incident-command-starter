# First 10 minutes card

Use this one-page card when an incident starts. Keep names out of the log.
Record role names only: Incident Commander, Ops, Comms, Scribe.

## Minute 0–2: Stabilize the channel

1. Open or join the incident channel.
2. Write the first timeline row: UTC time, what you see, your role, evidence pointer, action.
3. Page the primary on-call if you are not already that person.

## Minute 2–5: Declare and assign

1. Pick a working severity using `severity-levels-short.md`.
2. Name an Incident Commander. If nobody else is present, the first responder holds command.
3. Assign Ops, Comms, and Scribe if people are available. One person may hold more than one role.

## Minute 5–10: First update and next check

1. Post a short internal update: impact, severity, who holds command, next update time.
2. Capture evidence pointers (dashboard, log id, deploy id). Do not paste secrets or webhook URLs.
3. Decide the next action: mitigate, roll back, or gather one more fact.
4. Set a timer for the next update.

## Do not

- Do not debug in silence.
- Do not put customer personal data in the channel topic.
- Do not paste live webhook URLs or tokens into the timeline.
