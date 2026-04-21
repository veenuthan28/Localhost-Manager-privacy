# Privacy Policy — Localhost Manager

Localhost Manager does **not** collect, store, or transmit any user data to external servers. All data (saved ports, names, and status) is stored **locally** in your browser using `chrome.storage.local`. No information is sent to any external server or third-party service.

## Permissions Used

| Permission | Purpose                                    |
| ---------- | ------------------------------------------ |
| `storage`  | Save and retrieve your port list locally   |
| `tabs`     | Open localhost URLs in a new browser tab   |
| `alarms`   | Schedule background pings every 30 seconds |

## Network Requests

The only network requests made by this extension are `fetch()` calls to `http://localhost:<port>` — your own local machine — to check whether a saved port is reachable. These requests never leave your device.
