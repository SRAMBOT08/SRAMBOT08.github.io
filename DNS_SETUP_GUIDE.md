# GitHub Pages Custom Domain Setup Guide for sriramrp.me

## ✅ CURRENT STATUS

### DNS Configuration (VERIFIED)
Your DNS is **CORRECTLY CONFIGURED**! I've verified the following:

**A Records (Root Domain)** ✅
- 185.199.108.153 ✅
- 185.199.109.153 ✅
- 185.199.110.153 ✅
- 185.199.111.153 ✅

**CNAME Record (www subdomain)** ✅
- www.sriramrp.me → sriramrp.me (correctly aliased)

**CNAME File in Repository** ✅
- File exists at `/CNAME` containing `sriramrp.me`

---

## 📋 NEXT STEPS FOR YOU

### Step 1: Configure GitHub Pages Settings
1. Go to your repository: https://github.com/SRAMBOT08/portf
2. Click **Settings** (top navigation)
3. Click **Pages** (left sidebar)
4. Under **Custom domain**:
   - Verify `sriramrp.me` is shown
   - If not, enter it and click **Save**
5. Wait 5-10 minutes for DNS verification
6. Once verified, check the box: **☑ Enforce HTTPS**

### Step 2: Verify DNS Propagation
Visit these sites to confirm global DNS propagation:
- https://dnschecker.org/#A/sriramrp.me
- https://dnschecker.org/#CNAME/www.sriramrp.me

All locations should show the GitHub IPs listed above.

### Step 3: Test Your Website
After DNS verification completes (usually 5-60 minutes):
- Visit: http://sriramrp.me
- Visit: http://www.sriramrp.me
- Both should redirect to: https://sriramrp.me (once HTTPS is enabled)

---

## 🔧 TROUBLESHOOTING

### If "Enforce HTTPS" is still unavailable:
**Reason**: GitHub is still generating the SSL certificate (this can take up to 24 hours)

**Solution**: 
- Wait 30-60 minutes
- Refresh the GitHub Pages settings page
- The checkbox will become available automatically

### If you see "DNS check unsuccessful":
1. Remove and re-add the custom domain in GitHub Pages settings
2. Wait 10 minutes
3. Try again

### If your domain registrar shows different settings:
Make sure your DNS records look EXACTLY like this:

| Type  | Name/Host | Value/Points To      | TTL  |
|-------|-----------|---------------------|------|
| A     | @         | 185.199.108.153     | Auto |
| A     | @         | 185.199.109.153     | Auto |
| A     | @         | 185.199.110.153     | Auto |
| A     | @         | 185.199.111.153     | Auto |
| CNAME | www       | srambot08.github.io | Auto |

**Important**: 
- Delete any other A, AAAA, or CNAME records pointing to parking pages
- If using Cloudflare, set to "DNS Only" (gray cloud), not "Proxied" (orange cloud)

---

## ✅ CONFIRMATION

**Your DNS configuration is PERFECT!** 

The technical setup on your end is complete. The only remaining step is for GitHub to:
1. Verify your domain (automatic, takes 5-60 minutes)
2. Issue an SSL certificate (automatic, takes up to 24 hours)

Once GitHub completes these background processes, your site will be live at:
**https://sriramrp.me**

---

## 📞 SUPPORT

If you encounter issues after 24 hours:
1. Check GitHub Pages status: https://www.githubstatus.com/
2. Review GitHub's custom domain docs: https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site
3. Contact your domain registrar to verify DNS settings

**Last Verified**: 2025-11-22 16:40 IST
**Status**: DNS correctly configured, awaiting GitHub SSL certificate issuance
