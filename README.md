# Client Audit Tracker

Open `index.html` in a current browser. The prototype uses plain HTML, CSS and JavaScript with no package install or build step. A local web server can also serve the directory if browser settings restrict storage for local files.

Add a client, then use Process Log to record actions across the five audit stages. Use the demo account switcher to try stage permissions and verify that the Editor can close a client at stage five. Switch to Owner to reopen a client, unlock a row, review admin actions, or change demo permissions.

The browser stores records locally. The account switcher simulates roles and provides no authentication or security boundary. Use synthetic data. The prototype has no shared database, document storage, CRM integration, or live user accounts.

The storage adapter and workflow rules are in `index.html`. The backend phase should move identity, permissions, and audit history to the server and make closure, reopening, and locking atomic with their audit records.
