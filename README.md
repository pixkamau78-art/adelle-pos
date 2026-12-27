# Adelle POS

Sell. Manage. Grow. A point of sale that runs as a static website, with Supabase for sign-in and data.

## 1. Supabase (already done)
The project **adelle-pos** (Frankfurt) exists, `supabase/schema.sql` has been applied and `config.js` points to it.
To move to another project: run `supabase/schema.sql` in its SQL Editor, then put its URL and publishable key in `config.js`. Never use the `service_role` / secret key.

## 2. Put it on GitHub Pages
1. Create a repository on github.com (for example `adelle-pos`). On a free GitHub account it must be **public** to use Pages.
2. On the new repository page choose **uploading an existing file**, drag in everything inside this folder, and commit.
   Make sure the `icons`, `supabase` and `vendor` folders go up too.
3. **Settings > Pages > Build and deployment:** Source "Deploy from a branch", branch `main`, folder `/ (root)`. Save.
4. After a minute your site is at `https://YOUR-USERNAME.github.io/adelle-pos/`.

## 3. Tell Supabase the web address
**Authentication > URL Configuration:** set **Site URL** to your Pages address and add the same address under **Redirect URLs**.
Without this, confirmation and password-reset emails point to the wrong place.

## 4. First run
1. Open the site, choose **Create an account**, and confirm the email.
2. Unlock with PIN `1234`, then **Settings > Users & Access**: change both default PINs.
3. **Settings > Business**: enter your name, phone and address.
4. In Supabase, **Authentication > Sign In / Providers**: turn off **Allow new users to sign up**, unless other businesses should be able to register.

Supabase's built-in email sender is heavily rate limited. Set up your own SMTP under **Authentication** before relying on password resets.

## Before real use: limits to know
- **One login per business.** Owner and cashier PINs are a screen lock, not security. Anyone with the business email and password can reach all data.
- **Use one selling device at a time.** Two tills selling at the same moment can repeat receipt numbers or miscount stock.
- **Offline:** an already signed-in device keeps selling and syncs when the connection returns. Do not clear browser data while changes are waiting.
- **Not a tax invoice system.** Receipts are not sent to KRA eTIMS.
- Export a backup regularly (Settings > Backup & Sync).

## Updating
Replace the changed files in the repository. Keep your own `config.js`.
