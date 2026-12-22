# Geeplex Monitor+

Machine power monitoring dashboard for the Geeplex three-phase current sensor node.
Shows each machine as Running, Abnormal, Connection error or Off, with current and
voltage for L1, L2 and L3.

## Files
- `index.html` – the whole dashboard (one file, no build step).
- `gateway/dashboard-websocket.conf` – Mosquitto lines that let a browser connect (port 12599, secure WebSocket; the nodes use 12598, MQTT over TLS).
- `real-device-telemetry.json` – a real reading from node e831cdd7c1d4, in the node firmware's format.
- `gateway/acl-dashboard.conf` – read-only `dashboard` account for the ACL.
- `sample-telemetry.json` – one example node reading. Drop it on the page to test without a gateway.

## Deploy
Static site. On Vercel: import this repository, Framework Preset "Other", no build command, Deploy.

## Connect live
Install the broker's `ca.crt` (CN=RPi4-MQTT-CA) as a trusted root on the viewing computer,
then in "Connect live to the gateway" use `wss://129.159.225.13:12599` (the default),
user `dashboard` and its password if the broker requires one.

Never commit passwords, `ca.key` or `server.key` to this repository.
