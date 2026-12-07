# Client Audit Tracker

Open `index.html` in a current browser. The prototype uses plain HTML, CSS and JavaScript with no package install or build step. A local web server can also serve the directory if browser settings restrict storage for local files.

A fresh browser starts with an empty client list. Choose an account with write access, then open **Clients → Add client** to get started. When an existing browser loads this version, the tracker removes untouched sample clients and keeps clients with manually entered activity. Use the demo account switcher to try stage permissions. The Editor can record stage-five actions. Only the Owner can close or reopen clients and lock or unlock rows. The Owner can also review admin actions and change demo permissions.

The browser stores records locally. The account switcher simulates roles and provides no authentication or security boundary. Use synthetic data. The prototype has no shared database, document storage, CRM integration, or live user accounts.

Use **Work year** to browse a cycle and **Start year** as Owner to carry the latest earlier roster forward. Each year keeps its own plans, actions, closures, and history. Existing records from before annual cycles stay together under the year of their earliest recorded activity. In **Clients → Work plan**, enter the start date, deadline, and calendar days for each stage. The tracker shows reminders for open clients from two days before their deadline while the site is open.

The storage adapter and workflow rules are in `index.html`. The backend phase should move identity, permissions, and audit history to the server and make closure, reopening, and locking atomic with their audit records.
