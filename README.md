# Orata International · Cement ERP

Web-based ERP for Orata International Limited (Mines & Minerals), Kenya: production planning, kiln, grinding, quality control, silos, ready-mix, weighbridge, sales with KRA eTIMS fields and 16% VAT, dealers, procurement, machinery, electrical and mechanical logs, logistics, daily expenses, revenue, profit and loss, general ledger, attendance with shifts and overtime, and payroll with PAYE, NSSF, SHIF and Housing Levy.

- Single-page app in `index.html` (plain JavaScript, no build step), hosted on GitHub Pages.
- Sign-in and shared live data use Firebase Authentication and Cloud Firestore (project `orata-erp`). Access is controlled by Firestore security rules per role.
- The Firebase web config in the page is a public identifier, not a secret.

## Users
The first administrator is created once with **First-time setup** on the sign-in page. After that, administrators add users under **Settings → Users**. Usernames and strong passwords are generated there (or all standard role logins at once with **Create standard logins**), shown once to copy or download.
