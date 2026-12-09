MEESHO BUSINESS MANAGER — BROWSER-ONLY BUILD
================================================

WHAT THIS IS
------------
A single-page HTML/CSS/JavaScript application. It does not need Node.js,
React, npm, a build step, or any local software installation. Firebase's
browser SDK and Chart.js are loaded from public CDNs.

FILES
-----
index.html       The web application.
firestore.rules  Firestore rules that isolate each user's records.
README.txt       Setup and deployment notes.

DEPLOY WITH GITHUB + VERCEL (NO NODE.JS)
----------------------------------------
1. Extract the project ZIP on your computer.
2. Open the extracted meesho-business-manager folder. The files index.html,
   firestore.rules, and README.txt should be directly inside it.
3. Create a GitHub repository. A PRIVATE repository is a sensible default.
4. Upload the three files so index.html is at the ROOT of the repository.
   Do not upload only the outer folder as a nested directory. The repo should
   look like:
       index.html
       firestore.rules
       README.txt
5. Open https://vercel.com/ and choose Add New > Project.
6. Connect GitHub if prompted, then Import the repository you just created.
7. In the project configuration use:
       Framework Preset: Other
       Root Directory: ./
       Build Command: leave blank
       Install Command: leave blank
       Output Directory: .
8. Click Deploy. No package.json, Node.js, npm install, or build command is
   required for this static HTML/CSS/JavaScript app.
9. After deployment, note your production hostname, for example:
       your-project.vercel.app

CONNECT FIREBASE
----------------
1. Open https://console.firebase.google.com/ and select project:
   pars-collections
2. In Build > Authentication > Sign-in method, enable Google.
3. In Authentication > Settings > Authorized domains, add the exact
   production hostname from Vercel (for example your-project.vercel.app).
   Add a custom domain here too if you connect one. Preview deployment URLs
   may have different hostnames and may need to be added separately if you
   want Google sign-in to work on those previews.
4. In Build > Firestore Database, create a database if one does not exist.
5. Open Firestore Database > Rules, replace the rules with the contents of
   firestore.rules, and publish them. Do NOT use open test-mode rules.
6. Open the Vercel production URL and sign in with the Google account you
   intend to use for this business workspace.

UPDATING THE APP
----------------
When GitHub is connected to Vercel, pushing a new commit to the production
branch (usually main) triggers a new deployment automatically. Vercel can
also create preview deployments for other branches and pull requests.

IMPORTANT BROWSER / HOSTING NOTES
---------------------------------
- Do not rely on double-clicking index.html (file://). Browser module imports
  and Google sign-in require a normal web origin. Use the HTTPS Vercel URL.
- This is static hosting. It does not run a Node.js server or backend code.
- The Firebase web config is embedded in index.html. Firebase web API keys
  identify the project and are not authorization secrets; access control is
  provided by Firebase Authentication and Firestore Security Rules.
- Keep Firestore rules restrictive. Never publish permissive rules such as
  allow read, write: if true.
- Consider Firebase App Check and appropriate Google Cloud API-key
  restrictions before using the app with important business data.

DATA MODEL
----------
Records are stored under:
  users/{your Firebase Auth UID}/products/{docId}
  users/{your Firebase Auth UID}/suppliers/{docId}
  users/{your Firebase Auth UID}/purchases/{docId}
  users/{your Firebase Auth UID}/orders/{docId}
  users/{your Firebase Auth UID}/returns/{docId}
  users/{your Firebase Auth UID}/expenses/{docId}
  users/{your Firebase Auth UID}/settlements/{docId}
  users/{your Firebase Auth UID}/accounts/{docId}
  users/{your Firebase Auth UID}/cashTransactions/{docId}
  users/{your Firebase Auth UID}/stockMovements/{docId}
  users/{your Firebase Auth UID}/settings/{docId}

CURRENT FUNCTIONAL COVERAGE
---------------------------
- Google sign-in and sign-out.
- Per-user Firestore read/write isolation using the included rules.
- Dashboard with sales/profit/stock/settlement summaries and charts.
- Product and supplier records; low-stock inventory view.
- Purchase entry updates product stock and a weighted landed unit cost.
- Meesho order entry snapshots product and packaging costs.
- Delivered/Reconciled order status deducts stock once; cancelling a delivered
  order reverses that stock movement. A return can restore stock when marked
  Sellable after inspection.
- Expenses, settlements, account records and cash ledger.
- Operating P&L, product profitability report, price calculator.
- CSV export for tables, product CSV import, JSON backup and restore.

ACCOUNTING / WORKFLOW LIMITATIONS TO KNOW
----------------------------------------
This is a useful first working release, not yet a fully audited ERP matching
all items in the original specification. In particular:
- Meesho order and settlement CSV column-mapping/import workflows are not yet
  implemented; only product CSV import is included at present.
- Expense and purchase payments are not automatically posted to an account
  ledger. Record actual cash movements in Cash Flow as separate transactions.
- Purchases, returns, settlements and cash ledger entries are shown as
  finalized and are not editable from the table to reduce accidental ledger
  changes. For corrections, use explicit reversing/adjustment records in a
  later accounting workflow.
- Partial order returns, refund reconciliation, tax-credit treatment, GST
  reporting, supplier partial-payment allocation, receipt uploads, notifications,
  audit history and complete PWA/offline support still need further work.
- Figures depend on what you enter. Estimated marketplace charges are not
  substituted for actual settlement statements.

TESTING NOTE
------------
The HTML module syntax was checked locally. A live Firebase authentication and
Firestore round-trip test still has to be performed against your project after
you enable Google sign-in, create Firestore, and publish the rules.
