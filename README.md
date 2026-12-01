# ThriftSwitch timer

Wakes the ThriftSwitch server every 10 minutes so scheduled Chat prompts run
on time (the server's host sleeps when idle). It only sends an empty POST with
a shared secret; the secret lives in this repository's Actions secrets
(`SCHEDULER_SECRET`) and is never printed.

- `scheduler.yml` — the timer.
- `keepalive.yml` — one empty commit a month, because GitHub pauses schedules in
  public repositories after 60 days without activity.

Public so its Actions minutes are free. It holds no code, data or keys.
