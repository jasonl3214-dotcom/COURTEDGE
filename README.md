# CourtEdge Website - Deployment Guide

## 📁 Your Complete Website Files

```
courtedge-website/
├── index.html                      ← Home page (landing page)
├── courtedge_dashboard.html        ← Live NBA picks dashboard
├── courtedge_picks_history.html    ← Public pick history
├── courtedge_blog.html             ← Blog with SEO articles
├── courtedge_pick_tracker.html     ← Personal pick tracker
├── courtedge_admin.html            ← Admin panel (password protected)
└── README.md                       ← This file
```

## 🚀 Deploy to GitHub Pages (FREE)

### Step 1: Create GitHub Account
1. Go to **github.com**
2. Sign up for free
3. Verify your email

### Step 2: Create Repository
1. Click **"New Repository"** (green button top right)
2. Repository name: `courtedge` (or any name you want)
3. Make it **Public**
4. ✅ Check "Add a README file"
5. Click **"Create repository"**

### Step 3: Upload Your Files
1. Click **"Add file"** → **"Upload files"**
2. Drag and drop ALL 6 HTML files from your computer:
   - index.html
   - courtedge_dashboard.html
   - courtedge_picks_history.html
   - courtedge_blog.html
   - courtedge_pick_tracker.html
   - courtedge_admin.html
3. Scroll down and click **"Commit changes"**

### Step 4: Enable GitHub Pages
1. Click **"Settings"** tab (top of page)
2. Click **"Pages"** in left sidebar
3. Under "Source" → select **"main"** branch
4. Click **Save**
5. Wait 1-2 minutes

### Step 5: Get Your Live URL
Your website will be live at:
```
https://YOUR-USERNAME.github.io/courtedge/
```

Example: If your GitHub username is `johnsmith`, your site is:
```
https://johnsmith.github.io/courtedge/
```

---

## 📝 How to Update Your Website

### Option 1: GitHub Web Interface (Easiest)
1. Go to your repository on GitHub
2. Click on the file you want to edit (e.g., `courtedge_picks_history.html`)
3. Click the **pencil icon** (Edit this file)
4. Make your changes
5. Scroll down → **"Commit changes"**
6. Changes go live in 1-2 minutes

### Option 2: Re-upload Files
1. Make changes to files on your computer
2. Go to GitHub repository
3. Click **"Add file"** → **"Upload files"**
4. Upload the changed files (they'll overwrite the old ones)
5. Commit changes

---

## 🔐 Admin Panel Access

**URL:** `https://YOUR-USERNAME.github.io/courtedge/courtedge_admin.html`

**Default Password:** `courtedge2025`

⚠️ **IMPORTANT:** Change the password before going live!

1. Open `courtedge_admin.html` in a text editor
2. Find this line near the top of the `<script>` section:
   ```javascript
   const ADMIN_PASSWORD = "courtedge2025";
   ```
3. Change `"courtedge2025"` to your own password
4. Save and re-upload the file to GitHub

---

## 📊 How the Workflow Works

### When You Want to Post Picks:

1. **Go to Admin Panel**
   - Open `https://YOUR-USERNAME.github.io/courtedge/courtedge_admin.html`
   - Log in with your password

2. **Generate AI Pick**
   - Enter matchup (e.g., "LAL @ BOS")
   - Click "Generate AI Pick"
   - Review the suggestion

3. **Edit & Approve**
   - Adjust units, odds, confidence, or analysis if needed
   - Click **"Publish Pick"**

4. **Update Public Page**
   - Click **"Export Picks"** button
   - Copy the JSON code
   - Go to GitHub → Edit `courtedge_picks_history.html`
   - Find the `const PICKS = [...]` array
   - Replace it with your new JSON
   - Commit changes

5. **After Games Finish**
   - Go back to admin panel
   - Click Win/Loss/Push on pending picks
   - Export and update public page again

---

## 🎨 Customization Tips

### Add Your Own Domain (Optional - ~$12/year)
1. Buy a domain at **Namecheap** or **Google Domains**
   - Good options: `courtedge.com`, `courtedge.bet`, `courtedge.ai`
2. Follow GitHub's custom domain setup guide
3. Your site becomes `courtedge.com` instead of `username.github.io`

### Change Colors
All pages use CSS variables. Find this at the top of each file's `<style>` section:
```css
:root {
  --electric: #00d4ff;  /* Change to your color */
  --gold: #ffaa00;
  --green: #00e59b;
  /* etc. */
}
```

### Add Google Analytics (Track Traffic)
1. Sign up at **analytics.google.com**
2. Get your tracking code
3. Paste it before `</head>` in each HTML file

---

## 🔗 Share Your Website

Once live, share these URLs:

- **Home:** `https://YOUR-USERNAME.github.io/courtedge/`
- **Today's Picks:** `https://YOUR-USERNAME.github.io/courtedge/courtedge_dashboard.html`
- **Track Record:** `https://YOUR-USERNAME.github.io/courtedge/courtedge_picks_history.html`
- **Blog:** `https://YOUR-USERNAME.github.io/courtedge/courtedge_blog.html`

---

## ❓ Troubleshooting

**Site not loading after 5 minutes?**
- Check Settings → Pages → make sure "main" branch is selected
- Try visiting the exact URL with `/index.html` at the end

**Navigation links broken?**
- Make sure ALL files are uploaded (not just index.html)
- File names are case-sensitive — use lowercase

**Admin panel password not working?**
- Clear your browser cache
- Make sure you saved the file after changing the password

**Picks not showing on history page?**
- Make sure you copied the FULL JSON array from admin export
- Check browser console for errors (F12 → Console tab)

---

## 🎯 Next Steps After Launch

1. **Connect Mailchimp** for email signups (free up to 500 subscribers)
2. **Create Discord server** for community
3. **Post first picks** on Feb 20th
4. **Start building audience** on Twitter/Reddit
5. **Track record publicly** — wins AND losses

---

## 📞 Need Help?

- GitHub Pages Docs: https://pages.github.com/
- Markdown Guide: https://guides.github.com/features/mastering-markdown/
- HTML/CSS Help: https://developer.mozilla.org/

---

**You're ready to launch! 🚀**

All 6 pages are connected, navigation works, and you can deploy everything for FREE in the next 10 minutes.
