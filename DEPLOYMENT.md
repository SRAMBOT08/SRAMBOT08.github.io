# Deployment Guide for sriramrp.me

Congratulations on purchasing your domain! Here is the step-by-step guide to hosting your portfolio on **GitHub Pages** and connecting it to `sriramrp.me`.

## Step 1: Push Your Code to GitHub

You already have a local git repository. You need to push your latest changes (including the new sections and the `CNAME` file) to GitHub.

Run these commands in your terminal (VS Code terminal):

```bash
git add .
git commit -m "Add Stats, Goals, and CNAME for custom domain"
git push origin main
```

## Step 2: Configure GitHub Pages

1. Go to your GitHub repository: [https://github.com/SRAMBOT08/portf](https://github.com/SRAMBOT08/portf)
2. Click on **Settings** (top tab).
3. On the left sidebar, click on **Pages**.
4. Under **Build and deployment**:
   - **Source**: Select `Deploy from a branch`.
   - **Branch**: Select `main` and folder `/ (root)`.
   - Click **Save**.
5. Under **Custom domain**:
   - You should see `sriramrp.me` already filled in (because we added the `CNAME` file).
   - If not, type `sriramrp.me` and click **Save**.
   - Check the box **Enforce HTTPS** (it might take a few minutes to become available).

## Step 3: Configure DNS Records (Important!)

You need to tell your domain registrar (where you bought the domain, e.g., GoDaddy, Namecheap, Hostinger) to point `sriramrp.me` to GitHub's servers.

1. Log in to your domain registrar's dashboard.
2. Find the **DNS Settings** or **DNS Management** for `sriramrp.me`.
3. **Delete** any existing A records or CNAME records that might be parking the domain.
4. **Add the following records**:

**A Records (Point to GitHub IPs):**
| Type | Name (Host) | Value | TTL |
|------|-------------|-------|-----|
| A | @ | 185.199.108.153 | Auto/Default |
| A | @ | 185.199.109.153 | Auto/Default |
| A | @ | 185.199.110.153 | Auto/Default |
| A | @ | 185.199.111.153 | Auto/Default |

**CNAME Record (For www subdomain):**
| Type | Name (Host) | Value | TTL |
|------|-------------|-------|-----|
| CNAME | www | SRAMBOT08.github.io | Auto/Default |

## Step 4: Wait for Propagation

DNS changes can take anywhere from a few minutes to 24 hours to propagate globally.
- Once done, visiting `http://sriramrp.me` should show your portfolio!
- GitHub will automatically generate an SSL certificate (HTTPS) for you.

## Troubleshooting

- **404 Error**: Ensure your `index.html` is in the root folder (it is).
- **Site not secure**: Wait for GitHub to issue the certificate (can take up to 24h).
- **Changes not showing**: Hard refresh your browser (`Ctrl + Shift + R`) or clear cache.
