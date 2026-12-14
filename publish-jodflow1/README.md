# JOD-FLOW original: signed Auto-Update

For the original JOD-FLOW only. Do not use this channel with JOD-FLOW 2.2.

## Windows 10/11 x64: one-time migration

1. Close the original JOD-FLOW. Back up app/config.json and app/update-public.pem.
2. In app/config.json, change only updateUrl to: https://raw.githubusercontent.com/jodj8121-max/Jod-Flow/main/publish-jodflow1/
3. Replace app/update-public.pem with the update-public.pem from this directory. Keep app/update-rev.txt and your data.
4. Reopen Start JOD FLOW.cmd and check for updates.

This directory is an update channel, not a standalone installer.
