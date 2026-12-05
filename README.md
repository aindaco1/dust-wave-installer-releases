# Dust Wave Installer

Install Scheduler, Store, Pool or Portfolio in your own GitHub and Cloudflare accounts. Each installation has its own public repository and admin dashboard.

**[Download Dust Wave Installer](https://github.com/aindaco1/dust-wave-installer-releases/releases/latest)**

## Set up a site

1. Open the release’s **Assets** and choose the installer for your computer. On macOS, open the disk image and drag Dust Wave Installer to Applications. On Windows, open the setup executable. On Debian or Ubuntu, open the Debian package in your software installer. Launch **Dust Wave Installer** and choose an app.
2. Name your site. In **GitHub account**, sign in to GitHub or create an account. Choose **Create a GitHub setup token**. Check the account on GitHub, keep the preselected permissions, choose a **7-day expiration**, and generate the token. Paste it into the installer and choose **Connect this GitHub account**. Check the username shown, the proposed site owner, and your admin email. [Create a GitHub account](https://github.com/signup)
3. Connect Cloudflare and choose where the site will live. The wizard suggests a repository name, detects your time zone and checks for address conflicts. Review the settings and choose **Create public repository**. Anyone can read files and their history, including Portfolio drafts and uploads and Store or Pool draft content. [What people can see on GitHub](#what-people-can-see-on-github)
4. Follow the service steps for your app and choose **Deploy app**. GitHub Actions runs the build in your repository. Use **Continue setup** to return to the installation, check progress, or finish a DNS change. When the installer verifies the site, open and bookmark its **admin** link. Replace the sample content and check settings there before sharing your site.

The GitHub setup token grants access to public repositories and workflows, user profile and email, and organization membership. It can apply to other public repositories you can access. The installer keeps it in memory for this session. After setup, revoke it in GitHub’s **Personal access tokens → Tokens (classic)** settings. Reconnect when you next need to deploy or update. [Manage or revoke GitHub tokens](https://github.com/settings/tokens)

| Product | Hosting and setup | What you receive |
| --- | --- | --- |
| Scheduler | Cloudflare Worker with assets and a SQLite Durable Object, Google Calendar, Turnstile, Resend | A paused booking page with a sample meeting type. Connect the calendar and verify the schedule in admin before enabling bookings. |
| Store | GitHub Pages storefront and a Cloudflare checkout Worker, KV, Durable Object, R2, Stripe sandbox, Turnstile, Resend | A sample physical item with variants, a download and a ticket. Configure inventory and confirm test fulfillment in Store. |
| Pool | GitHub Pages campaign site and a Cloudflare pledge Worker, KV, Durable Objects, Stripe sandbox, Turnstile, Resend | One fictional campaign with two reward tiers and an update. Verify test pledging and deadline settlement in Pool. |
| Portfolio | GitHub Pages, Cloudflare Worker and D1, GitHub publishing app, Resend | Owner-branded visitor site and editor. A fictional gallery, writing sample and bio start in the draft. Publish uses the owner’s GitHub repository. |

Use an HTTPS address where the app owns the root path. Portfolio, Store and Pool publish static files to GitHub Pages using a custom domain or the owner’s root GitHub Pages repository. Store checkout and Pool pledges go directly to their respective Cloudflare Workers and Stripe. GitHub Free supports Pages from a public repository. Serving Pages from a private repository requires an eligible paid plan. For a workers.dev address, choose the actual Worker name and your account’s registered subdomain. The wizard checks for conflicting hostnames. [GitHub Pages availability](https://docs.github.com/en/pages/getting-started-with-github-pages/what-is-github-pages) · [Custom domains for GitHub Pages](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site)

## Connect the app’s services

Choose **Continue setup** to reopen an installation. The service panels are specific to that app.

- **Resend, all four apps.** Authorize your Resend team, then choose a sending domain or add one you control. Review the outgoing mail records. The installer can add missing records in Cloudflare and request verification. If another provider hosts DNS, open the domain in Resend for assisted setup or copy the displayed records. Once verified, choose a From address. You can send a test message to the installation owner and check its delivery status. Deployment can create a sending-only key restricted to the verified domain. [Resend domains](https://resend.com/domains)
- **Stripe, Store and Pool.** Create or select a sandbox and enter its test keys. The installer identifies the account and checks access to the app’s checkout resources. After Worker deployment, configure the webhook to subscribe to the app’s events and install its signing secret. Run a sample purchase or pledge with a Stripe test card, then follow the endpoint link to confirm a successful delivery. Live payment activation is a separate step in the generated app’s release instructions. [Stripe testing](https://docs.stripe.com/testing)
- **Google Calendar, Scheduler.** A single calendar owner can use Google’s Personal mode onboarding. Workspace or shared installations can use the guided Internal or External setup. The installer supplies the exact redirect URI. In the optional local source workflow, if Google Cloud CLI is signed in, you can select a project, check Calendar API status and enable it from the wizard. You can also complete those steps in the linked Console. Import the web client JSON on your computer or enter the client details manually. After deployment, open Scheduler admin, connect your Google account, choose the calendars, and verify the connection. [Google Auth Platform setup](https://support.google.com/cloud/answer/15544987)

Use the generated project’s release instructions to replace samples and configure live operation.

## What people can see on GitHub

Anyone can read files saved to a public GitHub repository, even before they appear on your website. Editing or deleting a file can leave an earlier version visible in Git history.

- **Pool.** Saving a campaign draft or uploading campaign media can make it visible on GitHub before you publish. Email addresses entered as campaign report recipients can also appear there. [Pool FAQ](https://thepool.fund/docs/#who-can-see-my-campaign-draft-on-github)
- **Store.** A product saved as a draft can already be readable on GitHub, along with catalog media uploaded to the repository. The product file can also contain the email addresses you enter for daily reports. Paid download files are delivered from the store’s private R2 bucket.
- **Portfolio.** Saving a draft writes it to GitHub. Uploaded images, videos and PDFs can be readable there before you publish them on the site.
- **Scheduler.** Public configuration includes the site’s display name and time zone. Scheduler stores bookings in the owner’s Cloudflare account and keeps calendar credentials with the Worker.

For Store and Pool reports, choose a project email address you are comfortable sharing publicly.

## Updates and resuming setup

Reopen Dust Wave Installer and choose **Continue setup** if you closed the app during deployment. This verifies the installation and removes its temporary GitHub Actions credentials. Bookmark the admin address to manage the site.

Choose **Check for updates** to compare your installed code with the reviewed release. An eligible update opens a pull request that preserves your content, including edits, drafts and removed samples. If you customized application code, the installer lists the files to review. You choose when to merge and deploy.

## Downloads

The macOS disk image is for Apple Silicon Macs. Windows uses an x64 setup executable. Debian and Ubuntu use the amd64 Debian package. The Windows executable is unsigned and Windows may show its publisher warning. Each download has a SHA-256 digest in the release.

The Portfolio starter includes approved code and fictional demonstration material. Replace the samples with your own content before sharing your site.
