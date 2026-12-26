# Cloudflare Worker Setup Guide for Tracking GitHub Pages (`updates.xml`)

This guide summarizes how to use a free Cloudflare Worker as an HTTP `302` redirect proxy in front of a GitHub Pages file (`updates.xml`) so that Java HTTP clients (such as NetBeans Update Center) can read the XML cleanly while Clicktag logs every request.

---

## 1. How the Architecture Works

Java HTTP clients (`HttpURLConnection`, `java.net.http.HttpClient`, and NetBeans' Update Center) do not execute JavaScript or HTML `<meta>` redirects, nor do they load tracking pixels. However, they natively follow standard HTTP `302` protocol redirects.

1. **Client Request:** NetBeans requests your Cloudflare Worker URL (e.g., `https://nb-ste-plugins.<your-subdomain>.workers.dev`).
2. **Background Analytics Ping:** The Worker asynchronously sends a `GET` request to Clicktag's tracking pixel (`https://clicktag.io/noscript.gif`) using `ctx.waitUntil(...)` so it adds zero latency to the response.
3. **HTTP `302` Redirect:** The Worker immediately returns an HTTP `302 Found` redirect pointing to `https://stefanofornari.github.io/nb-ste-plugins/updates.xml`.
4. **Seamless XML Delivery:** Java follows the `302` redirect and downloads the raw `updates.xml` directly from GitHub Pages.

---

## 2. Step-by-Step Deployment via Cloudflare Dashboard

### Step 1: Create a Free Cloudflare Account
1. Sign up for a free account at `https://www.cloudflare.com/sign-up`.
2. In the left sidebar of the dashboard, navigate to **Compute (Workers)** -> **Workers & Pages**.

### Step 2: Create the Worker
1. Click **Create** (or **Create Application**).
2. Select **Start with Hello World!** under the **Workers** tab.
3. Name the Worker (e.g., `nb-ste-plugins`).
   - Cloudflare will assign a free `*.workers.dev` account subdomain (you can customize this on first setup).
4. Click **Deploy**.

### Step 3: Add the Redirect and Tracking Code
1. Open your Worker's overview page and click **Edit code** in the top-right corner.
2. Replace the default code in `worker.js` / `index.js` with the complete script below:

```javascript
export default {
  async fetch(request, env, ctx) {
    const incomingUrl = new URL(request.url);
    const baseOrigin = "https://stefanofornari.github.io";
    const basePath = "/nb-ste-plugins";

    // Map root or /registry to /updates.xml; forward any other file (e.g., .nbm) by its exact filename
    let resolvedFile = incomingUrl.pathname;
    if (resolvedFile === "/" || resolvedFile === "" || resolvedFile === "/registry") {
      resolvedFile = "/updates.xml";
    }

    const fullPath = `${basePath}${resolvedFile}`;
    const targetUrl = `${baseOrigin}${fullPath}`;

    // Build the Clicktag tracking pixel URL with the full /noscript.gif path
    const trackingUrl = new URL("https://clicktag.io/noscript.gif");
    trackingUrl.searchParams.set("hostname", "stefanofornari.github.io");
    trackingUrl.searchParams.set("path", fullPath);

    // Send the tracking hit asynchronously without slowing down NetBeans
    ctx.waitUntil(
      fetch(trackingUrl.toString(), {
        headers: {
          // Standard browser User-Agent prevents Clicktag's bot filter from dropping Java requests
          "User-Agent": "Mozilla/5.0 (X11; Linux x86_64; rv:133.0) Gecko/20100101 Firefox/133.0",
          "Referer": targetUrl
        }
      })
    );

    // Return a standard HTTP 302 redirect that Java HTTP clients follow natively
    return Response.redirect(targetUrl, 302);
  }
};
```

3. Click **Deploy** in the top-right corner to publish the changes.

### Step 4: Verify and Update Links
1. Test the Worker URL (`https://nb-ste-plugins.<your-subdomain>.workers.dev`) in a browser or HTTP client to confirm it redirects to `updates.xml` and records a hit in Clicktag.
2. Update your `nb-ste-plugins` portal page and plugin `layer.xml` Update Center URLs to use the new `workers.dev` URL.

---

## 3. Troubleshooting & Account Management

### Fixing `SSL_ERROR_NO_CYPHER_OVERLAP` on a New Subdomain
- **Cause:** When creating a brand-new `*.workers.dev` subdomain, Cloudflare needs 5 to 15 minutes to generate and propagate the free edge SSL/TLS certificate. Until provisioning completes, HTTPS connections fail with `SSL_ERROR_NO_CYPHER_OVERLAP`.
- **Resolution:**
  1. Wait **5–15 minutes** after creating or renaming your subdomain.
  2. In your Worker dashboard, go to **Settings** -> **Domains & Routes** and confirm the `workers.dev` route status is **Enabled**.
  3. Test in a **new private/incognito window** so your browser does not reuse a cached failed TLS handshake.

### Changing Your `workers.dev` Subdomain
1. Log into the Cloudflare Dashboard (`https://dash.cloudflare.com/`).
2. Go to **Compute (Workers)** -> **Workers & Pages**.
3. On the **Overview** page, locate **Account details** / **Worker subdomain** on the right-hand sidebar.
4. Click **Change** next to your current subdomain (e.g., `stefano-fornari.workers.dev`), enter the new subdomain (e.g., `stefanofornari`), and save.
5. **Notes:**
   - Renaming the subdomain applies account-wide to all Workers.
   - Changing to a new subdomain triggers fresh SSL certificate provisioning (allow 5–15 minutes before testing).
   - If the dashboard blocks renaming an already-claimed subdomain, open a free Cloudflare Account Support ticket.

---

## 4. Key Caveats & Limits
- **Free Tier Quota:** Cloudflare Workers includes **100,000 free requests per day** with no credit card required.
- **Bot Filtering:** Spoofing a `Mozilla/5.0` `User-Agent` header in the Worker's `fetch()` call ensures Clicktag does not discard requests originating from Java's default `Java/...` user agent.
- **Existing Installations:** Existing NetBeans installations will continue polling the old GitHub Pages URL until users update their Update Center URL or install a plugin update containing the new `layer.xml` endpoint.
