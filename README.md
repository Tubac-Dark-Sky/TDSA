# Tubac Dark Sky Association website

Build, publish, and maintain the TDSA website and its donation/merchandise checkout.

**Documentation date: January 1, 2027.** 

## 1. What runs where

| Component | Location | Purpose |
| --- | --- | --- |
| Website repository | <https://github.com/Tubac-Dark-Sky/TDSA> | Stores the public HTML, CSS, JavaScript, and assets |
| Public website | <https://tubac-dark-sky.github.io/TDSA/> | GitHub Pages serves the website |
| Donation/order form | <https://tubac-dark-sky.github.io/TDSA/donate-order.html> | Combines donations, merchandise, shipping, and an optional contribution |
| Donor recognition | <https://tubac-dark-sky.github.io/TDSA/donors.html> | Publishes names, donor types, and designations |
| Checkout service | <https://tdsa-checkout.tubacdsa.workers.dev> | Cloudflare Worker validates the order and creates Stripe Checkout |
| Stripe | TDSA's Stripe account | Collects payments, stores payment records, sends receipts, and manages payouts |

The website is plain HTML/CSS/JavaScript. **There is no website compilation step, framework, or npm build command.** Uploading the site files publishes them through GitHub Pages. The checkout service is deployed separately.

The combined form uses **Stripe Checkout**. This preserves one payment for the customer's chosen donation, merchandise, and shipping. It requires a private checkout service because a Stripe secret key cannot be placed in public HTML.

### Cloudflare's role in checkout

Cloudflare runs the **private checkout service between the website and Stripe**:

1. **GitHub Pages displays the form** and calculates the customer's order summary in the browser.
2. **Cloudflare receives the order**, validates the selections, and recalculates merchandise prices, shipping, and the optional 3% contribution. The server's calculation prevents a customer from changing the browser's total to pay a different price.
3. Using the **Stripe secret key stored privately in Cloudflare**, the Worker asks Stripe to create a Checkout Session for the validated amount and returns its checkout address to the browser.
4. **Stripe collects payment** on its secure checkout page. Card details go to Stripe; they are not collected by the GitHub website or the Worker.
5. When the customer returns, **Cloudflare asks Stripe for the payment status**. The website reports payment received only after Stripe confirms it. A return URL alone is not proof of payment.

Cloudflare handles the checkout logic; **Stripe handles card details and money**. Stripe pays the available funds to the bank account configured in TDSA's Stripe account. Cloudflare does not hold those funds.

For this combined custom donation/merchandise form, a private service is essential. Cloudflare is the service provider chosen for this implementation. GitHub Pages serves static files and cannot run this private server-side code or safely hold a Stripe secret key.

### Current payment status

- Stripe was tested in its testing environment, then connected to a live secret key.
- Live Checkout Session creation was verified. No payment was submitted during that connection check.
- PayPal is shown as an option but remains unavailable until separately configured.
- Square has been removed from the website's payment choices.
- Customer thank-you email addresses are collected. A separate automatic donation thank-you or itemized staff order-email service has **not** been implemented.

## 2. Source files to retain

The current local website source is:

```text
tubac_dark_sky_refresh
```

The checkout source is in a separate local directory:

```text
TDSA_Stripe_Setup
```

Retain both directories when making a complete backup. The GitHub website repository alone does not necessarily contain the checkout source.

### Website files

```text
TDSA/                         # GitHub repository root
├── index.html                # Main page, photos, resources, news, and navigation
├── styles.css                # Main website and donor-page styling
├── site.js                   # Mobile navigation behavior
├── donate-order.html         # Standalone form; contains its own CSS and JavaScript
├── donors.html               # Public donor recognition table
├── README.md                 # This guide
└── assets/
    ├── tubac-logo-mmt.png
    ├── tubac-cowboy.jpg
    ├── tubac-arts-night.jpg
    ├── tumacacori-comet.jpg
    ├── presidio-wagon-night.jpg
    ├── tubac-east-night.jpg
    ├── moon-over-mountains.png
    ├── tubac-panorama.jpeg
    ├── whipple-observatory.jpg
    ├── mmt-night.jpg
    ├── TDSA_News.2612.pdf
    ├── tdsa-tshirt.png
    ├── tdsa-sticker.png
    ├── red-flashlight.png
    └── cosmos-reflection.png
```

### Checkout files

```text
TDSA_Stripe_Setup/
├── checkout-worker.mjs       # Catalog, validation, Stripe requests, and routing
├── alternative-providers.mjs # Imported PayPal/Square adapters; retain this file
├── wrangler.jsonc            # Worker name, public settings, and rate-limit binding
├── package.json
├── package-lock.json
└── tests/
    ├── stripe.mjs
    └── providers.mjs
```

The alternative-provider module must remain beside the main Worker module because it is imported, even while Stripe is the only connected provider. Its presence does not activate PayPal.

Do not publish files such as `node_modules`, `.wrangler`, `.env`, `.dev.vars`, the donor spreadsheet, or authentication files. The spreadsheet includes private information that is not part of the public donor page.

## 3. Accounts and local tools

You need:

- A GitHub user with access to the `Tubac-Dark-Sky/TDSA` repository.
- Access to the Cloudflare account containing `tdsa-checkout` and the `tubacdsa.workers.dev` subdomain.
- Appropriate access to TDSA's Stripe account, including its API keys and payment records.
- A text editor for HTML/CSS/JavaScript/Markdown.
- Python 3 for the optional local website preview.
- Node.js and npm for the checkout service.
- Git if using terminal-based repository updates instead of GitHub's upload page.

### Node and Wrangler versions

The deployment worked with **Node.js 22.14.0 and Wrangler 4.172.1**. 

For a reproducible rebuild using the existing toolchain, open the checkout source directory and run:

```bash
node --version
npm --version
npm install --save-dev --save-exact wrangler@4.172.1
npx wrangler --version
```

Keep `package-lock.json`. On subsequent installations of that recorded dependency set, use:

```bash
npm ci
```

Do not assume that installing the newest Wrangler will work with an older Node installation. Upgrade Node and Wrangler together when intentionally updating the toolchain. An npm message saying packages are “looking for funding” is informational, not a failure.

## 4. Prepare the static website

1. Start from the current website files above, or clone the existing repository into a new local directory.
2. Keep `index.html` at the repository root, not inside an extra parent folder.
3. Keep `styles.css`, `site.js`, `donate-order.html`, and `donors.html` beside it.
4. Put images and documents in `assets`, preserving the exact filenames and capitalization used in HTML.
5. Preserve the photograph credits and relevant captions. The gallery credits John Ashley; check credits when adding new photographs.
6. Review the page text, external links, current newsletter, and report labels before publishing.

If creating a new local clone, run this from the directory where you want to keep it:

```bash
git clone https://github.com/Tubac-Dark-Sky/TDSA.git TDSA-website
cd TDSA-website
```

If you already have a clone, use that directory instead. Do not clone another repository inside the existing one.

The prepared source directory also contains a few old backup/preview files. Copy the website files listed above, rather than indiscriminately uploading every file in that directory.

### Preview on Mac

From the website directory:

```bash
python3 -m http.server 8000 --bind 127.0.0.1
```

Open:

```text
http://127.0.0.1:8000/
http://127.0.0.1:8000/donate-order.html
http://127.0.0.1:8000/donors.html
```

Keep that terminal running while previewing; press Control-C to stop it. If port 8000 is already in use, choose another port and use the corresponding URL.

**Local preview is for layout and form calculations.** The deployed checkout service accepts the GitHub website's origin, not localhost. A local preview may show Stripe as unavailable even while the published website works. Test the actual payment flow from the published GitHub Pages URL.

## 5. Publish with GitHub Pages

Use the existing repository when updating this website. If rebuilding the repository from scratch, create a public repository named `TDSA` under the `Tubac-Dark-Sky` organization/account you control.

1. Upload the website files to the repository root, preserving the `assets/` directory.
2. Open the repository's **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**.
4. Select branch **main** and folder **/ (root)**, then save.
5. Wait for the Pages deployment to finish; check the repository's Actions/deployment status if necessary.
6. Visit <https://tubac-dark-sky.github.io/TDSA/> and verify the page and links.

Upload the files **inside** an update ZIP; GitHub Pages does not unpack a ZIP placed in the repository. Adding images to the existing `assets` folder should not remove the older photographs.

The main page's **Donate or shop TDSA items** button already links to `donate-order.html`, and **Meet our donors** links to `donors.html`.

### Update through the GitHub website

1. Open the repository's Code page.
2. Choose **Add file → Upload files**.
3. Upload the changed HTML/CSS/JavaScript and any new assets at their matching paths.
4. Commit the changes with a short description.
5. Wait for deployment, then reload the published page.

For a small form change, only replace `donate-order.html`. Do not redeploy the Cloudflare Worker unless the checkout code or its configuration also changed.

### Update using Git

From your local repository, after editing the required files:

```bash
git status --short
git add index.html styles.css site.js donate-order.html donors.html README.md assets
git diff --cached --stat
git commit -m "Update TDSA website"
git pull --rebase origin main
git push origin main
```

Adjust the `git add` list to the files you actually changed. Review changes before committing. Commit or stash unrelated local changes before pulling with rebase; otherwise Git rejects the pull. If a rebase reports conflicts, resolve them before pushing. Do not force-push to bypass a conflict.

### Search-engine visibility

The current `index.html` and `donors.html` include:

```html
<meta name="robots" content="noindex,nofollow">
```

This was part of the review version. Remove that tag from the relevant pages if you want search engines to index them. It does not prevent people with the URL from visiting.

## 6. Deploy the private checkout service

### 6.1 Sign into Cloudflare and verify the email

Create/sign into the Cloudflare account that will own this Worker. Complete email verification in the browser; **My Profile** should show the address as verified.

In the checkout source directory:

```bash
npx wrangler login
npx wrangler whoami
```

Confirm that Wrangler is using the intended account. If it uses an old login, refresh it:

```bash
npx wrangler logout
npx wrangler login
```

### 6.2 Check Worker configuration

The existing `wrangler.jsonc` contains:

```json
{
  "name": "tdsa-checkout",
  "main": "checkout-worker.mjs",
  "compatibility_date": "2026-12-29",
  "compatibility_flags": ["nodejs_compat"],
  "upload_source_maps": true,
  "observability": {"enabled": true, "head_sampling_rate": 1},
  "vars": {
    "PAYPAL_ENV": "sandbox",
    "SQUARE_ENV": "sandbox",
    "SITE_URL": "https://tubac-dark-sky.github.io/TDSA/donate-order.html"
  },
  "ratelimits": [{
    "name": "CHECKOUT_LIMITER",
    "namespace_id": "481411",
    "simple": {"limit": 30, "period": 60}
  }]
}
```

`SITE_URL` must be the exact public form URL. The Worker uses its origin for its browser-origin checks and the full URL for Stripe's success/cancel return pages. The rate limiter is required; the configured limit is approximate and shared by requests to each endpoint at a Cloudflare location.

Retain the compatibility date for this rebuild. Test code/runtime changes before intentionally upgrading it. If deploying in another Cloudflare account with a conflicting rate-limit namespace, select an appropriate unique namespace identifier.

### 6.3 Deploy

```bash
npx wrangler deploy
```

For a new account, Wrangler may ask you to register a `workers.dev` subdomain. Enter **only**:

```text
tubacdsa
```

Do not enter `https://` or `.workers.dev`. This subdomain is already registered to the current account; another account would need its own available name.

The expected service URL for the existing setup is:

```text
https://tdsa-checkout.tubacdsa.workers.dev
```

If Cloudflare assigns a different URL during a rebuild, use that actual URL in the form. There is no need to move the website's DNS or transfer its hosting away from GitHub Pages.

## 7. Connect Stripe, test first, then go live

### 7.1 Obtain a test secret

1. Sign into TDSA's Stripe account.
2. Open the account selector at the upper left and choose **Switch to sandbox**.
3. Select an existing sandbox or create one, such as `TDSA Test`.
4. Open **API keys** in that testing account.
5. Copy a secret key: `sk_test_…` or `rk_test_…`.

The prefixes mean:

| Prefix | Meaning | Usable by this checkout service? |
| --- | --- | --- |
| `pk_test_` / `pk_live_` | Publishable/browser key | No |
| `sk_test_` | Test secret key | Yes |
| `rk_test_` | Restricted test secret key | Yes, with suitable permissions |
| `sk_live_` | Live secret key | Yes; real payments |
| `rk_live_` | Restricted live secret key | Yes, with suitable permissions; real payments |

For a restricted key, grant **Checkout Sessions → Write**. Write includes Read, which is used to verify payment status after checkout. If Stripe reports an additional required permission, review the named permission rather than granting unrestricted access automatically.

### 7.2 Store the key in Cloudflare

From the checkout source directory, run this command **exactly**:

```bash
npx wrangler secret put STRIPE_SECRET_KEY
```

`STRIPE_SECRET_KEY` is the variable's literal name. **Do not replace it with your key in the command.** Paste the actual key only at the hidden **Enter a secret value** prompt.

Save a new key in a password manager. Live secret values will not be available to reveal again later. Never place a secret in HTML, GitHub, this README, screenshots, or chat. If you lose a live key, create a replacement and install it through the same prompt; revoke an old unused key after confirming nothing else depends on it.

### 7.3 Connect the form to the Worker

In `donate-order.html`, confirm:

```js
const PAYMENT_API_URL = 'https://tdsa-checkout.tubacdsa.workers.dev';
```

This is a **public service address**, not an API key. It belongs in the HTML. The secret belongs only in the Cloudflare Worker.

Upload the updated HTML to GitHub and wait for Pages to publish it. No publishable Stripe key is required in this particular HTML implementation because the browser redirects to the Checkout Session created by the server.

### 7.4 Test from the published form

1. Start a fresh order on the published website.
2. Enter test contact details and select a donation and/or merchandise.
3. Check pickup/shipping and the summary total.
4. Click **Review donation and order**.
5. Choose **Card — Stripe**, then **Pay securely with Stripe**.
6. Confirm Stripe is showing a testing checkout. Use card `4242 4242 4242 4242`, any valid future expiration date, and a three-digit CVC.
7. Complete the test payment.
8. The return page should show **Stripe TEST payment completed**.
9. Check the test payment in the same Stripe sandbox.

Check donation-only, merchandise pickup, merchandise shipping, and cancelled checkout. Also check that a shipping quote is requested for unsupported shipping combinations. Use test keys and Stripe test values for integration testing, not real card details.

### 7.5 Enable live payments

After testing and Stripe account activation:

1. Switch back to the **live TDSA Stripe account**.
2. Create/copy its `rk_live_…` or `sk_live_…` secret with the required permissions.
3. Run the same command:

   ```bash
   npx wrangler secret put STRIPE_SECRET_KEY
   ```

4. Paste the live key at the prompt.
5. Refresh the website and start a fresh order; do not continue an old testing checkout.

**Replacing the test secret with the live secret enables real payments on the published form.** There is no additional website toggle. Do not use the `4242…` test card in live mode. Replacing the secret with a test key later would put that public checkout back into testing mode, so coordinate future testing rather than silently switching a live public service.

## 8. Notifications, receipts, orders, and payouts

### Payment notifications to TDSA staff

In Stripe, open **Communication preferences**:

<https://dashboard.stripe.com/settings/communication-preferences>

Enable email for **Successful payments**. Each Stripe team member configures their own notification preferences. Add another staff member through Stripe's team settings if they need access and alerts.

### Customer receipts and thank-you notes

The form collects the customer's email directly below the donation amount and verifies it with a second email field. The Worker passes it to Stripe as the checkout email and payment receipt email. Review Stripe's customer email/branding settings and business contact information.

The same address can be used by TDSA for a personal thank-you note. **Collecting the address does not automatically send a separate TDSA thank-you letter.** That workflow is currently manual.

### Merchandise fulfillment

Open the paid transaction in Stripe. The integration attaches the buyer's name, phone, item IDs/quantities, pickup/shipping choice, and notes as metadata. Shipping details are attached when applicable. Checkout also contains the individual line items and charges.

Item IDs include `black-m` (black Medium shirt), `navy-xl`, `sticker`, `flashlight`, and `book`. The shirt size codes are `s`, `m`, `l`, `xl`, and `2xl`.

Use the verified Stripe payment record for fulfillment. A website summary or screenshot can still represent an unpaid order. A fully itemized staff order email and an automated fulfillment webhook have not been added; the current workflow is Stripe notifications plus staff review.

### Where the money goes

Stripe holds received funds in the Stripe account associated with the live key, deducts applicable fees, and pays available funds to that account's configured bank account according to its payout schedule. Review the bank destination and schedule in Stripe's **Payout settings**:

<https://dashboard.stripe.com/settings/money-management>

The website and Cloudflare do not hold payment funds. Actual bank account details and credentials do not belong in this repository.

## 9. Merchandise, shipping, and form maintenance

### Prices and catalog

Current prices are:

| Item | Price (USD) |
| --- | ---: |
| Black or navy T-shirt, S/M/L/XL/2XL | 25 |
| Tubac Dark Sky sticker | 5 |
| Red LED flashlight | 10 |
| The Cosmos In A Reflection, by Terence J Lee | 20 |

The form has one T-shirt image shared across the shirt choices and one image for each other product. Images open at full size when selected.

**When changing a price, update both catalogs:**

- `CATALOG` in `donate-order.html`, for the displayed estimate.
- `CATALOG` in `checkout-worker.mjs`, for the authoritative server price.

If adding/removing item IDs or changing supported quantities, update both sides and their validation together. Deploy the Worker, publish the HTML, and verify a fresh order. The browser does not get to choose an authoritative price.

### Shipping rules

Local pickup in Tubac is free. Domestic shipping charges currently implemented are:

| Shirt quantity | Shipping |
| --- | ---: |
| One | $8 |
| Two | $12 |
| Four or more | $20 |
| Three | Quote required |
| Accessories-only shipment | Quote required |
| International shipment | Quote required |

The shipping-address section remains visible inside **Shipping outside of Tubac**. Its fields become enabled and required when the customer selects shipping for merchandise. For pickup or donation-only orders, an address is not required.

The charge follows the selected shirt quantity automatically. For quote-required orders the form opens a clearly labeled email draft for the customer to send; it does not collect payment for an unknown shipping amount.

To change shipping rules or rates, update the form's `orderState()` and the Worker's `validateOrder()` consistently. Update the visible rate panel, then test boundary cases. There is no separate manually maintained Stripe shipping-price catalog in this implementation.

### Optional card-processing contribution

The optional contribution is 3% of:

```text
donation + merchandise + known shipping
```

It is rounded to cents and added to the total. It is a contribution toward fees, not a guarantee that it exactly matches Stripe's fee. Change both browser and server calculations if changing the percentage.

### Donor recognition page

Use the latest donor spreadsheet as the source, but publish only:

1. Website/display name, using the specified website name where supplied.
2. Type of donor.
3. Designation.

Do not publish donation amounts, private email addresses, phone numbers, postal addresses, internal notes, or the workbook itself. Preserve user-approved corrections instead of replacing them with blank spreadsheet cells. The current page includes Lynn Nickles and Naomi Fink; Naomi's designation was explicitly set to **Resident Donor**.

To update the page manually, edit rows inside `donors.html`'s `<tbody>`, retaining the three-column table. Escape special HTML characters where needed. Keep separate recognition entries when the same donor appears under different categories; do not collapse them solely because their name repeats.

### News, reports, photographs, and lighting guidance

- Edit main-page content in `index.html` and its shared layout in `styles.css`.
- The order form has its own inline CSS/JavaScript; editing `styles.css` alone will not restyle that form.
- Add a new newsletter PDF to `assets`, update its link/date in the News section, and label old documents as archives.
- Keep the 2026 annual report labeled as in progress until the final report is supplied.
- Preserve gallery captions/credits, MMT/Whipple photographs, and full-size image links.
- The lighting illustration is inline SVG in `index.html`. Its spill/path effects use gradients defined in the same SVG.
- The main page still includes a separate SCVCC membership link. That is not the TDSA Stripe donation route.

## 10. Checks before publishing changes

For website-only changes:

- Verify the main page, donors page, and order form at desktop and phone widths.
- Confirm images load and text does not overflow.
- Confirm the Donate/shop and donor links resolve to the intended local HTML files.
- Check email confirmation, quantity limits, shipping-address requirements, and totals.
- Confirm Square remains absent from the form's payment choices.
- Ensure no secret keys or private donor data were copied into public files.

For checkout changes, run the included local tests from the checkout directory:

```bash
node tests/stripe.mjs
node tests/providers.mjs
```

These use fictional orders and mocked payment-provider APIs; they do not charge cards or require real credentials. They are not a substitute for a real Stripe sandbox checkout after changing the integration.

Use a fresh review/checkout after changes. If the payment outcome is uncertain, check Stripe's record before attempting payment again.

### Read-only service check

To check which provider bindings are present without submitting an order:

```bash
curl -sS -X POST \
  'https://tdsa-checkout.tubacdsa.workers.dev/payment-options' \
  -H 'Origin: https://tubac-dark-sky.github.io' \
  -H 'Content-Type: application/json' \
  --data '{}'
```

For the current Stripe-only setup, expect:

```json
{"stripe":true,"paypal":false,"square":false}
```

This checks configuration presence. It does **not** prove the key has valid permissions or identify test versus live mode. A successful provider checkout verifies more than this flag does. Visiting the Worker's root URL directly can return an error because it is an API service, not a web page.

## 11. Troubleshooting from the actual setup

| Symptom | Action |
| --- | --- |
| `workers.dev` subdomain rejected | Enter only `tubacdsa`, not the full URL. |
| Cloudflare error 10034: email not verified | Complete verification for the same email shown by `npx wrangler whoami`. Check My Profile. Refresh Wrangler's logout/login if necessary. |
| Secret edit says latest Worker version is not deployed | Run `npx wrangler deploy`, wait for success, then run `npx wrangler secret put STRIPE_SECRET_KEY` again. |
| New Wrangler requires a newer Node version | Use the recorded compatible pair or intentionally upgrade Node. This setup retained Wrangler 4.172.1. |
| Stripe still says not connected | Check the published HTML's `PAYMENT_API_URL` and the Worker's exact secret name. The secret must be named `STRIPE_SECRET_KEY`. Localhost origin checks also cause local previews to appear disconnected. |
| A secret's name appears to be the actual API key | The name/value were entered in the wrong places. Create the correctly named secret with the exact command above. In Cloudflare Worker Settings → Variables and Secrets, remove the misnamed entry while retaining `STRIPE_SECRET_KEY`. Do not share that listing. |
| Stripe rejects a `pk_…` key | Install a secret (`rk_…` or `sk_…`) at the hidden prompt, from the intended test/live account. |
| Stripe reports missing permissions | Edit the restricted key's permissions in Stripe. Checkout Session creation needs Write, and status retrieval needs Read. |
| `payment_method_types` is no longer supported | The existing code was corrected to use `allowed_payment_method_types[0] = card`. Do not restore the removed parameter when copying old source. |
| Idempotency key reused with different parameters | Click Edit order, then Review donation and order again to create a fresh reference after request changes. Do not make every automatic retry use a different key. |
| Generic checkout failure | Deploy the current Worker: it now displays Stripe's explanation with keys redacted. Review the failed POST `/v1/checkout/sessions` in Stripe Workbench Logs when more detail is needed. Do not share Authorization headers or keys. |
| Correct local page, old published page | Confirm the correct repository/path was updated and Pages finished deploying; reload without the browser's cached page. |
| Missing photos or stylesheet | Check filename capitalization and relative paths. Avoid putting the entire site inside another folder or nesting `assets/assets`. |
| Customer requests a shipping option with no listed price | Use the shipping-quote workflow; do not invent a charge in just the browser. |

The Worker currently pins Stripe API version `2026-12-16.endive`. When intentionally changing it, read Stripe's migration notes and test the request parameters again.

## 12. Optional future PayPal support

PayPal is not needed for Stripe to work. Adding it requires separate PayPal Business/developer setup, sandbox testing, and these Worker bindings:

- `PAYPAL_CLIENT_ID` and `PAYPAL_CLIENT_SECRET` as encrypted secrets.
- `PAYPAL_ENV` set to `sandbox` first, then `production` when ready.
- A strong, stable `CHECKOUT_STATE_SECRET` used for signed return-state verification.
- A private Workers KV namespace bound as `ORDER_RECORDS`.

The adapter retains original fulfillment requests in private KV for 30 days. Do not publish those records. PayPal capture currently occurs on the buyer's return after approval; unattended reliability requires a verified webhook/reconciliation workflow, which is not included. See the checkout directory's provider guide before activating PayPal.

Square's adapter remains in the imported module, but Square has been deliberately excluded from the public form. Do not re-enable it as part of a routine rebuild.

## 13. Costs and backups

GitHub Pages is available free for a public repository. Cloudflare Workers has a free tier with usage limits; an account on a paid plan can incur subscription/usage charges. Check TDSA's actual Cloudflare billing plan rather than assuming there is no bill. Stripe charges processing fees according to the account's agreement. Any existing domain or GoDaddy charges are separate.

Keep backups of:

- The website source and assets.
- Both checkout modules, configuration, package files, and tests.
- The donor source spreadsheet in private storage.
- Account recovery arrangements and secret keys in an appropriate password manager, outside source control.

Do not back up/share authentication configuration, logs, or dependency folders by indiscriminately uploading the entire development directory to GitHub. Keep the public website backup separate from private account and donor records.

The old GoDaddy page can link to the GitHub website. Configuring that link is a separate change in GoDaddy; it is not required to publish or operate the GitHub site.

## 14. Primary reference links

- [GitHub Pages publishing source](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)
- [GitHub Pages overview](https://docs.github.com/en/pages/getting-started-with-github-pages/what-is-github-pages)
- [Wrangler installation and updates](https://developers.cloudflare.com/workers/wrangler/install-and-update/)
- [Cloudflare email verification](https://developers.cloudflare.com/fundamentals/user-profiles/verify-email-address/)
- [Cloudflare secrets](https://developers.cloudflare.com/workers/configuration/secrets/)
- [Stripe API keys and permissions](https://docs.stripe.com/keys)
- [Stripe sandbox management](https://docs.stripe.com/sandboxes/dashboard/manage)
- [Stripe testing](https://docs.stripe.com/testing)
- [Stripe Checkout Session creation](https://docs.stripe.com/api/checkout/sessions/create)
- [Stripe removed-parameter migration](https://docs.stripe.com/changelog/endive/2026-09-30/remove-payment-method-types-checkout-sessions)
- [Stripe staff email notifications](https://support.stripe.com/questions/set-up-account-email-notifications)
- [Stripe payouts](https://docs.stripe.com/payouts)
- [Cloudflare Workers pricing](https://developers.cloudflare.com/workers/platform/pricing/)
- [Stripe pricing](https://stripe.com/pricing)
