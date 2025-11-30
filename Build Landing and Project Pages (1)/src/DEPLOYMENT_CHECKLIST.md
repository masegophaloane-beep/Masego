# Pre-Deployment Checklist ✅

## Files Ready for Deployment

### Configuration Files
- ✅ `vercel.json` - Client-side routing configuration
- ✅ `.gitignore` - Git ignore rules
- ✅ `README.md` - Project documentation

### Application Files
- ✅ `App.tsx` - Main app with routing
- ✅ `components/LandingPage.tsx` - Home page
- ✅ `components/Project1Page.tsx` - NexusLink project
- ✅ `components/Project2Page.tsx` - FreshBasket Web project  
- ✅ `components/Project3Page.tsx` - FreshBasket Mobile project
- ✅ `styles/globals.css` - Global styles

## GitHub Setup Commands

```bash
# Initialize repository
git init

# Add all files
git add .

# Commit changes
git commit -m "Initial commit - Masego Phaloane Portfolio"

# Create main branch
git branch -M main

# Add remote (replace with your GitHub repo URL)
git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPO_NAME.git

# Push to GitHub
git push -u origin main
```

## Vercel Deployment Steps

### Option 1: Via Vercel Dashboard (Recommended)
1. Go to https://vercel.com/new
2. Click "Import Git Repository"
3. Select your GitHub repository
4. Click "Deploy" (Vercel auto-detects settings)
5. Wait for deployment to complete
6. Your site is live! 🎉

### Option 2: Via Vercel CLI
```bash
# Install Vercel CLI globally
npm install -g vercel

# Login to Vercel
vercel login

# Deploy
vercel

# Deploy to production
vercel --prod
```

## Post-Deployment Testing

Test these URLs after deployment:
- [ ] Landing page: `https://your-site.vercel.app/`
- [ ] Project 1: `https://your-site.vercel.app/project-1`
- [ ] Project 2: `https://your-site.vercel.app/project-2`
- [ ] Project 3: `https://your-site.vercel.app/project-3`

Test these features:
- [ ] Navigation links work
- [ ] Smooth scrolling on landing page
- [ ] Project cards link to correct pages
- [ ] Back to Home buttons work
- [ ] All images load correctly
- [ ] Prototype buttons open in new tabs
- [ ] Download App button works (Project 3)
- [ ] Responsive design on mobile/tablet
- [ ] Gradient effects display correctly
- [ ] Contact links work

## Important Notes

### APK Download Link
The download button in Project 3 currently points to:
`https://drive.google.com/file/d/1o-nZ4wKGYyuhPfl7OCNspLr-l5U5ynkC/view?usp=drive_link`

To update this:
1. Upload your APK to Google Drive or another hosting service
2. Get the direct download link
3. Update line 225 in `/components/Project3Page.tsx`

### Custom Domain (Optional)
To add a custom domain after deployment:
1. Go to Vercel project settings
2. Navigate to "Domains"
3. Add your domain
4. Update your DNS records as instructed

### Environment Variables
Currently no environment variables are needed. If you add any in the future:
1. Never commit them to GitHub
2. Add them in Vercel Dashboard → Settings → Environment Variables

## Build Information

- **Framework**: React with Vite
- **Styling**: Tailwind CSS v4.0
- **Routing**: React Router v6
- **Icons**: Lucide React
- **Build Output**: `dist/` folder
- **Node Version**: Auto-detected by Vercel

## Troubleshooting

**404 on page refresh?**
- Ensure `vercel.json` is committed to your repo

**Build fails?**
- Check Vercel build logs
- Ensure all dependencies are in `package.json`
- Try building locally: `npm run build`

**Images not loading?**
- Verify image paths
- Check images are committed to repo
- Ensure Unsplash images are accessible

## Support Resources

- Vercel Docs: https://vercel.com/docs
- React Router: https://reactrouter.com
- Tailwind CSS: https://tailwindcss.com

---

🚀 Ready to deploy! Follow the steps above and your portfolio will be live in minutes.
