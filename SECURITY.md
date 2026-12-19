# Security policy

## Report a problem

Report it privately. Do not open a public issue.

- Email security@stochasticrobots.com
- Or use GitHub private vulnerability reporting on the repo concerned (Security tab, "Report a vulnerability")

Say what you found, where, and how to reproduce it. A short note is fine.

We reply within a week. We will tell you what we plan to do and when it is fixed.

## In scope

- The site, https://stochasticrobots.com
- The Cloudflare Workers behind it, including the relay that carries controller commands to a robot
- Firmware safety rules in the public build repos:
  - **Heartbeat**: a robot stops if commands stop arriving.
  - **Kill**: a kill command always wins and stops the motors.
  - **Clamp**: speed, angle and duration limits are enforced on the robot, not only in the browser.

A way around any of these is a security bug, even if it needs physical access to the network.

## Out of scope

- Third-party projects we link to (report those upstream)
- Denial of service by traffic volume
- Findings that need a stolen device or an already-compromised account

## Bounty

There is no bounty. We will credit you if you want that.
