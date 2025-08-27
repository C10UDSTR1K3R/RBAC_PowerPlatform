RBAC Power Platform Solution - Package (simplified)

Contents:
- dataverse_schema.json          -> Dataverse table definitions (simplified JSON schema)
- flow_access_request.json       -> Human-readable Power Automate flow definition (Access Request -> Approval -> Provision)
- flow_recertification.json      -> Human-readable Recertification flow
- modeldriven_sitemap.xml        -> Sitemap XML for model-driven admin app
- canvas_app_sample.json         -> Canvas app screens and Power Fx sample
- powerbi_instructions.txt       -> Instructions for creating Power BI reports
- aad_app_runbook.txt            -> Steps to register Azure AD app and grant Graph permissions
- README.txt                     -> this file

How to use:
1) Create a Power Platform Dev environment with Dataverse.
2) In Power Apps Maker Portal, create the tables listed in dataverse_schema.json (you can use the UI or a solution import if you convert to a solution XML).
3) Create Dataverse security roles (RBAC Admin, RBAC Approver, RBAC User) and map privileges.
4) Import or create the model-driven app using the sitemap XML as guidance (you may need to create the solution and manually add the sitemap).
5) Build Power Automate flows using flow_access_request.json and flow_recertification.json as step-by-step guides. Export/import via the Power Automate export experience if you prefer.
6) Create the canvas app screens from canvas_app_sample.json and paste Power Fx samples into the button formulas.
7) Register the Azure AD app per aad_app_runbook.txt. Store secrets in Key Vault.
8) Configure Power Automate HTTP actions to use client credentials to call Microsoft Graph for provisioning (or use the premium Microsoft Graph connector if available).
9) Enable Dataverse auditing and create flows to export audit logs to storage/Log Analytics for long-term retention.

Important caveats & limitations:
- This package contains human-readable artifacts and import guidance; it is **not** a fully built, signed Power Platform solution ZIP that will import automatically without manual steps. Creating a fully importable unmanaged solution requires exporting from a live Power Platform environment or building the raw solution XML/zip with correct GUIDs and component manifests.
- Graph API calls require admin consent and appropriate Microsoft Graph permissions.
- For production scale, consider batching/async patterns (Azure Functions) to avoid Power Automate throttling.
- For privileged directory roles rely on Entra PIM as authoritative for activation and lifecycle.

If you want, I can now:
- Attempt to generate a fully-structured solution ZIP (best-effort) that includes placeholder solution.xml + component files, which may still require manual GUIDs and environment-specific edits before import.
- Or I can generate individual exported flow zip files (Power Automate export format) and a minimal solution.xml that you can edit and import.


