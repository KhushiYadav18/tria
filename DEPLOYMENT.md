# 🚀 Deployment Guide - Vercel

This guide will walk you through deploying your Next.js Contact List Application to Vercel.

## Prerequisites

- A GitHub account
- Your project code pushed to a GitHub repository
- A Vercel account (free tier works perfectly)

## Step-by-Step Deployment

### Method 1: Deploy via Vercel Dashboard (Recommended for beginners)

1. **Push your code to GitHub**
   ```bash
   git init
   git add .
   git commit -m "Initial commit"
   git branch -M main
   git remote add origin <your-github-repo-url>
   git push -u origin main
   ```

2. **Sign up/Login to Vercel**
   - Go to [vercel.com](https://vercel.com)
   - Sign up or log in (you can use your GitHub account for easy integration)

3. **Import your project**
   - Click on "Add New..." → "Project"
   - Import your GitHub repository
   - Vercel will automatically detect it's a Next.js project

4. **Configure build settings** (usually auto-detected)
   - **Framework Preset**: Next.js (auto-detected)
   - **Root Directory**: `./` (default)
   - **Build Command**: `npm run build` (auto-detected)
   - **Output Directory**: `.next` (auto-detected)
   - **Install Command**: `npm install` (auto-detected)

5. **Deploy**
   - Click "Deploy"
   - Wait for the build to complete (usually 1-2 minutes)
   - Your app will be live with a URL like: `your-project-name.vercel.app`

### Method 2: Deploy via Vercel CLI (For advanced users)

1. **Install Vercel CLI**
   ```bash
   npm install -g vercel
   ```

2. **Login to Vercel**
   ```bash
   vercel login
   ```

3. **Deploy from your project directory**
   ```bash
   vercel
   ```
   - Follow the prompts
   - For production deployment, run: `vercel --prod`

## Automatic Deployments

Once connected to GitHub, Vercel will automatically:
- ✅ Deploy every push to `main` branch as production
- ✅ Create preview deployments for pull requests
- ✅ Show build logs and deployment status

## Environment Variables

If you need to add environment variables later:
1. Go to your project settings on Vercel
2. Navigate to "Environment Variables"
3. Add your variables
4. Redeploy the project

## Build Configuration

Your project is already configured correctly:
- ✅ `package.json` has the `build` script
- ✅ Next.js config is set up
- ✅ TypeScript is configured
- ✅ `.gitignore` excludes `node_modules` and `.next`

## Troubleshooting

### Build fails
- Check build logs in Vercel dashboard
- Ensure all dependencies are in `package.json`
- Verify Node.js version (Vercel uses Node 18.x by default)

### Environment variables not working
- Make sure they're added in Vercel dashboard
- Redeploy after adding variables

### Routing issues
- Next.js App Router should work automatically
- Check that your `src/app` structure is correct

## Custom Domain (Optional)

1. Go to your project settings on Vercel
2. Click "Domains"
3. Add your custom domain
4. Follow DNS configuration instructions

## Resources

- [Vercel Documentation](https://vercel.com/docs)
- [Next.js Deployment Guide](https://nextjs.org/docs/deployment)
- [Vercel Support](https://vercel.com/support)

---

🎉 **Congratulations!** Your app should now be live on Vercel!

