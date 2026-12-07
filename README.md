# Client Audit Tracker

Open `index.html` in a current browser. The prototype uses plain HTML, CSS and JavaScript with no package install or build step. A local web server can also serve the directory if browser settings restrict storage for local files.

A fresh browser starts with an empty client list. Choose an account with write access, then open **Clients → Add client** to get started. When an existing browser loads this version, the tracker removes untouched sample clients and keeps clients with manually entered activity. Use the demo account switcher to try stage permissions. The Editor can record stage-five actions. Only the Owner can close or reopen clients and lock or unlock rows. The Owner can also review admin actions and change demo permissions.

The browser stores records locally. The account switcher simulates roles and provides no authentication or security boundary. Use synthetic data. The prototype has no shared database, document storage, CRM integration, or live user accounts.

The storage adapter and workflow rules are in `index.html`. The backend phase should move identity, permissions, and audit history to the server and make closure, reopening, and locking atomic with their audit records.
