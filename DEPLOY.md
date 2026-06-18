# 🚀 Deploy to GitHub Pages

This guide will help you host **Mail Destroyer** on GitHub Pages so you can share it with the world!

## Step 1: Create a GitHub Repository

1. Go to [github.com](https://github.com) and log in
2. Click the **+** icon in the top right → **New repository**
3. Name it `mail-destroyer` (or whatever you want!)
4. Add a description: "A cathartic game to destroy rejection emails"
5. Choose **Public** (so others can play)
6. Click **Create repository**

## Step 2: Clone and Add Files

```bash
# Clone the repository
git clone https://github.com/YOUR-USERNAME/mail-destroyer.git
cd mail-destroyer

# Copy all these files into the folder:
# - index.html (landing page)
# - mail-destroyer.html (the game)
# - README.md (documentation)
# - .gitignore (optional)
```

## Step 3: Push to GitHub

```bash
# Add all files
git add .

# Commit with a message
git commit -m "Initial commit: Mail Destroyer game"

# Push to GitHub
git push origin main
```

## Step 4: Enable GitHub Pages

1. Go to your repository on GitHub
2. Click **Settings** (top right)
3. Scroll down to **Pages** (left sidebar)
4. Under "Source", select **Deploy from a branch**
5. Select **main** branch and **/ (root)** folder
6. Click **Save**
7. Wait 1-2 minutes for the site to build

## Step 5: Access Your Game!

Your game will be live at:
```
https://YOUR-USERNAME.github.io/mail-destroyer/
```

Or directly to the game:
```
https://YOUR-USERNAME.github.io/mail-destroyer/mail-destroyer.html
```

## 🎉 You're Done!

Share the link with friends, coworkers, or anyone dealing with job search frustrations!

---

## File Structure

```
mail-destroyer/
├── index.html              # Landing page (GitHub Pages home)
├── mail-destroyer.html     # The actual game
├── README.md              # Full documentation
├── DEPLOY.md              # This file
└── .gitignore             # Git ignore file
```

## Updating Your Game

If you make changes:

```bash
# Make your edits to the HTML files

# Commit and push
git add .
git commit -m "Update: Added new feature"
git push origin main
```

Changes will be live within 1-2 minutes!

---

## Tips & Tricks

### Custom Domain (Optional)
If you own a domain, you can point it to your GitHub Pages site:
1. In Settings → Pages, add your custom domain
2. Follow GitHub's instructions for DNS setup
3. [More info](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site)

### Making It More Discoverable
1. Add relevant tags/topics to your GitHub repo
2. Share on Twitter, LinkedIn, Reddit (r/webdev, r/jobsearch)
3. Add to collections like [Awesome GitHub Pages](https://github.com/topics/github-pages)

### Analytics (Optional)
Add Google Analytics to `index.html` to track gameplay:
```html
<!-- Add before closing </head> tag -->
<script async src="https://www.googletagmanager.com/gtag/js?id=GA_MEASUREMENT_ID"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());
  gtag('config', 'GA_MEASUREMENT_ID');
</script>
```

---

## Troubleshooting

### Site not showing up?
- Wait 1-2 minutes after enabling Pages
- Check that your branch is set to "main" and folder is "/" in Settings → Pages
- Clear your browser cache

### Game not loading?
- Make sure all three HTML files are in the root directory
- Check browser console (F12) for errors
- Try a different browser

### Want to update files?
Just commit and push again - GitHub Pages updates automatically within a couple minutes!

---

## Need Help?

- [GitHub Pages Documentation](https://docs.github.com/en/pages)
- [GitHub Pages Troubleshooting](https://docs.github.com/en/pages/getting-started-with-github-pages/troubleshooting-common-issues-with-github-pages)
- Check the Issues section of this repository

---

**Happy hosting!** 🚀
