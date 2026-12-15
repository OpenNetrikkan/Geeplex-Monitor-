# Geeplex Monitor+

Machine power monitoring dashboard for the Geeplex three-phase current sensor node.
Shows each machine as Running, Abnormal, Connection error or Off, with current and
voltage for L1, L2 and L3.

## Files
- `index.html` – the whole dashboard (one file, no build step).
- `gateway/dashboard-websocket.conf` – Mosquitto lines that let a browser connect (port 8884, secure WebSocket).
- `gateway/acl-dashboard.conf` – read-only `dashboard` account for the ACL.
- `sample-telemetry.json` – one example node reading. Drop it on the page to test without a gateway.

## Deploy
Static site. On Vercel: import this repository, Framework Preset "Other", no build command, Deploy.

## Connect live
Open the site on a computer on the factory network that trusts the gateway's `ca.crt`,
then in "Connect live to the gateway" enter `wss://mqtt-gw.local:8884`, user `dashboard` and its password.

Never commit passwords, `ca.key` or `server.key` to this repository.
