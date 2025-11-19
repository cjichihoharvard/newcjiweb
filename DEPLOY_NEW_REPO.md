# 🚀 Deploy to GitHub Pages (Simple Method)

Your portfolio is ready! Follow these steps to deploy to a **new repository** that will work perfectly with GitHub Pages.

## Step 1: Create New Repository

1. Go to: **https://github.com/new**

2. **Repository name:** `cjichihoharvard.github.io`
   - ⚠️ **Important:** Use EXACTLY this name (your username + .github.io)
   - This is a special GitHub Pages user site that serves from root `/`

3. Make it **Public**

4. **Don't** check "Initialize with README"

5. Click **Create repository**

## Step 2: Push Your Portfolio

GitHub will show you commands like this. Copy and run them in your Replit Shell:

```bash
git remote add new-origin https://github.com/cjichihoharvard/cjichihoharvard.github.io.git
git add docs/ client/src/App.tsx
git commit -m "Deploy portfolio to GitHub Pages"
git push new-origin main
```

OR if you want to replace your current repository:

```bash
git remote set-url origin https://github.com/cjichihoharvard/cjichihoharvard.github.io.git
git add docs/ client/src/App.tsx
git commit -m "Deploy portfolio"
git push -u origin main
```

## Step 3: Enable GitHub Pages

1. Go to your new repository: `https://github.com/cjichihoharvard/cjichihoharvard.github.io`

2. Click **Settings** → **Pages**

3. Under "Build and deployment":
   - Source: **Deploy from a branch**
   - Branch: **main**
   - Folder: **/docs**
   - Click **Save**

## Step 4: Visit Your Live Site! 🎉

After 1-2 minutes, your portfolio will be live at:

```
https://cjichihoharvard.github.io/
```

**That's it!** No subdirectory paths, no routing issues, just your beautiful portfolio!

---

## Why This Works

When you name a repository `username.github.io`, GitHub Pages serves it from the root path (`/`) instead of a subdirectory. This eliminates all the routing complexity we were dealing with before.

## To Update Your Portfolio Later

1. Edit content in `client/src/data/blogPosts.ts` or `client/src/data/galleryPhotos.ts`
2. Rebuild: `npm run build`
3. Update docs: `rm -rf docs/* && cp -r dist/public/* docs/ && touch docs/.nojekyll`
4. Push: `git add docs && git commit -m "Update" && git push`

Your site updates in 1-2 minutes!
