GLORYBOT — DEVICE-SCOPED DASHBOARD UPDATE

What this update changes:
- Each browser profile receives a persistent workspace ID in localStorage.
- Dashboard account rows and statistics are limited to accounts assigned to that workspace.
- Existing accounts without a workspace owner (legacy accounts) are hidden from dashboard statistics.
- Logs and legacy archive lists are hidden from a workspace with no owned accounts.
- A UID/password or token added from a workspace is assigned to that workspace.
- An account already assigned to another workspace cannot be reassigned by simply adding it again.
- Existing bot engine and UID/password / token add flow are retained.

Important limitations:
- This is a dashboard-level device separation, not strong account authentication. A browser workspace ID is not a password; do not treat it as protection against a technically skilled person or a shared/public device.
- The underlying bot engine still runs as one shared process on the Render service. This update does not create separate independent bot processes per phone.
- The device_account_owners.json file must persist on the Render disk along with accounts.json. If the service has no persistent disk, ownership assignments may be lost on restart/redeploy.
- Existing legacy accounts are intentionally hidden in the new dashboard. They are not deleted from accounts.json or accounts_archive.json.
- The old phone will also need to reload the page after deployment. Since old accounts have no known owner, they are hidden rather than automatically assigned to either phone.

Deploy:
1. Replace the repository contents with this ZIP (or upload the changed files).
2. Keep the existing Render start command and environment variables.
3. Ensure the Render persistent disk includes accounts.json and device_account_owners.json in the same writable application directory.
4. Open the dashboard on each phone in its normal browser profile. Each profile gets its own workspace ID.
5. Add your real UID/password accounts or use the existing TXT upload workflow.

No old bundled account data is deleted by this update.
