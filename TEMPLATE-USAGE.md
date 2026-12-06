# Template Usage Guide — `visual-support-template`

Use this GitHub **Template Repository** (`is_template: true`) to bootstrap a public support and documentation repository for any future STAXAM Power BI custom visual (such as **STAXAM BI Components** once authorized for public launch).

> [!CAUTION]
> **Publication Safety Gate:** Public support repositories are **NOT** open-source product repositories.
> Before publishing any repository instantiated from this template:
> 1. Never include proprietary source code, `.pbiviz`, `.pbix`, `.pbip`, credentials, internal engineering logs, or certification artifacts.
> 2. Publish only verified, owner-authorized facts matching `https://staxam.com` and the released package metadata.
> 3. Keep GitHub Discussions **disabled** until categories (`Announcements`, `Q&A`, `Troubleshooting & Workarounds`, `Ideas`) are configured and moderators are ready.

---

## Instantiation Checklist

1. **Create from Template (Private First):**
   ```powershell
   gh repo create staxam-bi/<product>-support --template staxam-bi/visual-support-template --private --description "Public support, documentation, and issue tracker for <PRODUCT_NAME>."
   ```
   *(Review everything privately and run `verify-public-safety.ps1` before switching visibility to `--public`.)*

2. **Replace All `{{PLACEHOLDER}}` Tokens & Set the Product Icon:**
   Update `README.md`'s header `<img src="...">` to point to the visual's canonical product icon (`assets/bi-components-icon.png` is pre-staged for **STAXAM BI Components**, while `assets/staxam-mark.svg` remains for the **STAXAM** publisher mark), and search the repository for `{{` to replace every placeholder with verified product data:
   - `{{PRODUCT_NAME}}` (e.g., `STAXAM BI Components`)
   - `{{PRODUCT_SLUG}}` (e.g., `bi-components`)
   - `{{PRODUCT_TAGLINE}}`
   - `{{PRODUCT_DESCRIPTION_EN}}` / `{{PRODUCT_DESCRIPTION_AR}}`
   - `{{PRODUCT_GUID_OR_ID}}` *(only if published/public)*
   - `{{LATEST_VERSION}}`
   - `{{TESTED_HOST_BASELINE}}`
   - `{{CERTIFICATION_STATUS}}`
   - `{{PRICING_AND_AVAILABILITY}}`
   - `{{DISTRIBUTION_CHANNEL}}` / `{{DISTRIBUTION_URL}}`
   - `{{WEBSITE_PRODUCT_URL}}` / `{{WEBSITE_PRODUCT_URL_AR}}`
   - `{{WEBSITE_SUPPORT_URL}}` / `{{WEBSITE_SUPPORT_URL_AR}}`
   - `{{PRIVACY_POLICY_URL}}` / `{{PRIVACY_POLICY_URL_AR}}`
   - `{{FIELD_WELLS_TABLE}}`

3. **Apply Labels & Configure Issues / Discussions:**
   - Update `.github/labels.yml` with `product: <product-slug>` and product-specific area labels.
   - Update `.github/ISSUE_TEMPLATE/*.yml` and `.github/DISCUSSION_TEMPLATE/*.yml` dropdowns (versions, components, areas).
   - Once ready to go public:
     - Switch visibility to Public only after owner sign-off.
     - Enable Issues (with `blank_issues_enabled: false`).
     - Configure the 4 Discussion categories (`Announcements`, `Q&A`, `Troubleshooting & Workarounds`, `Ideas`) and disable `General`/`Polls`/`Show and tell` BEFORE making Discussions live.
   - Update [docs/bi-components-adaptation-notes.md](docs/bi-components-adaptation-notes.md) if instantiating for **STAXAM BI Components**, then delete template-only files (`TEMPLATE-USAGE.md` and `docs/bi-components-adaptation-notes.md`) in the instantiated product repo.

4. **Verify Placeholder Replacement (Template vs Product Mode):**
   - On `staxam-bi/visual-support-template` itself, `.github/workflows/public-safety-guard.yml` detects the template repository name and allows `{{PLACEHOLDER}}` tokens plus template guide files.
   - On **every instantiated repository** (anything whose name is not `visual-support-template`), CI automatically enforces `UNREPLACED_TEMPLATE_TOKEN` and fails if `TEMPLATE-USAGE.md` or `docs/bi-components-adaptation-notes.md` are still present.
   - Before switching a newly instantiated private repository to Public, also run locally:
     ```powershell
     powershell -ExecutionPolicy Bypass -File verify-public-safety.ps1 -SingleRepoPath <path-to-instantiated-repo> -Mode product
     ```
