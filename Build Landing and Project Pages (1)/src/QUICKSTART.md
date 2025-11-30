# 🚀 Quick Start Guide

Get your portfolio live in 5 minutes!

## Step 1: Download & Extract

You've downloaded the complete portfolio code. Extract it to your preferred location.

## Step 2: Push to GitHub

Open terminal in the project folder and run:

```bash
# Initialize Git repository
git init

# Add all files
git add .

# Make first commit
git commit -m "Initial commit - Portfolio website"

# Rename branch to main
git branch -M main

# Create a new repository on GitHub, then add it as remote
git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPO_NAME.git

# Push to GitHub
git push -u origin main
```

## Step 3: Deploy to Vercel

### Option A: Vercel Dashboard (Easiest)

1. Go to **https://vercel.com** and sign in
2. Click **"Add New..." → "Project"**
3. Click **"Import Git Repository"**
4. Select your portfolio repository
5. Click **"Deploy"** (no configuration needed!)
6. Wait 30-60 seconds ⏱️
7. **Your site is live!** 🎉

### Option B: Vercel CLI

```bash
npm install -g vercel
vercel login
vercel --prod
```

## Step 4: Test Your Live Site

Visit your new Vercel URL and test:
- ✅ Landing page loads
- ✅ All 3 project pages work
- ✅ Navigation works smoothly
- ✅ Images display correctly
- ✅ Buttons and links function

## Step 5: Customize (Optional)

### Update Contact Information

Edit `/components/LandingPage.tsx` and search for:
- Email: Replace `masego.phaloane@example.com`
- Phone: Replace `+27 76 123 4567`

### Update APK Download Link

Edit `/components/Project3Page.tsx` line 225:
```tsx
href="YOUR_ACTUAL_APK_LINK_HERE"
```

### Update Social Links

Edit the contact section in `/components/LandingPage.tsx` and each project page.

## 📁 What's Included

```
✅ App.tsx                    - Main app with routing
✅ vercel.json                - Vercel config (routing)
✅ package.json               - All dependencies
✅ .gitignore                 - Git ignore rules
✅ README.md                  - Full documentation
✅ components/                - All React components
✅ styles/globals.css         - Theme & styles
```

## 🎯 Key Files Explained

| File | Purpose |
|------|---------|
| `vercel.json` | Makes React Router work on Vercel |
| `.gitignore` | Prevents unnecessary files in Git |
| `package.json` | Lists all project dependencies |
| `App.tsx` | Main routing configuration |
| `components/LandingPage.tsx` | Home page |
| `components/Project1Page.tsx` | NexusLink project |
| `components/Project2Page.tsx` | FreshBasket Web |
| `components/Project3Page.tsx` | FreshBasket Mobile |

## 🔧 Local Development (Optional)

To run locally before deploying:

```bash
# Install dependencies
npm install

# Start development server
npm run dev

# Build for production
npm run build

# Preview production build
npm run preview
```

## 🌐 Your Live URLs

After deployment, your pages will be available at:

- **Home**: `https://your-site.vercel.app/`
- **Project 1**: `https://your-site.vercel.app/project-1`
- **Project 2**: `https://your-site.vercel.app/project-2`
- **Project 3**: `https://your-site.vercel.app/project-3`

## 💡 Pro Tips

### Add Custom Domain
1. Go to Vercel project → Settings → Domains
2. Add your domain (e.g., masegophaloane.com)
3. Update DNS records as shown
4. Wait for SSL certificate (automatic)

### Enable Analytics
1. Go to Vercel project → Analytics tab
2. Click "Enable Analytics"
3. See visitor stats and performance

### Automatic Deployments
Every time you push to GitHub, Vercel automatically:
- ✅ Builds your latest code
- ✅ Runs checks
- ✅ Deploys to production
- ✅ Sends you a notification

## 🆘 Troubleshooting

**"404 Not Found" when I refresh a page?**
→ Make sure `vercel.json` is in your repo and committed

**Build fails on Vercel?**
→ Check the build logs in Vercel dashboard
→ Try building locally: `npm run build`

**Images not loading?**
→ Verify images are committed to GitHub
→ Check browser console for errors

**Changes not showing?**
→ Clear browser cache (Ctrl+Shift+R or Cmd+Shift+R)
→ Verify changes are pushed to GitHub

## 📚 Additional Resources

- **Full Documentation**: See `README.md`
- **Deployment Guide**: See `DEPLOYMENT_CHECKLIST.md`
- **Project Overview**: See `PROJECT_SUMMARY.md`
- **Vercel Docs**: https://vercel.com/docs
- **React Router**: https://reactrouter.com/en/main

## 🎉 That's It!

Your portfolio is now live and accessible worldwide. Share your link with potential clients and employers!

---

**Questions or Issues?**
- Check the other documentation files
- Visit Vercel support: https://vercel.com/support
- Consult React Router docs for routing questions

**Good luck with your portfolio!** 🚀✨
