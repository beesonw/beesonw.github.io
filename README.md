# William J. Beeson - Portfolio

Personal portfolio site deployed at [beesonw.github.io](https://beesonw.github.io)

## Deploying to GitHub Pages

### Step 1: Create the Repository

1. Go to [github.com/new](https://github.com/new)
2. Name the repository exactly: `beesonw.github.io`
3. Set it to **Public**
4. Do NOT initialize with a README (you already have one)
5. Click **Create repository**

### Step 2: Push the Code

Open a terminal in this `portfolio` folder and run:

```bash
git init
git add .
git commit -m "Initial portfolio site"
git branch -M main
git remote add origin https://github.com/beesonw/beesonw.github.io.git
git push -u origin main
```

### Step 3: Enable GitHub Pages

1. Go to your repository on GitHub: `github.com/beesonw/beesonw.github.io`
2. Click **Settings** (tab at top)
3. In the left sidebar, click **Pages**
4. Under **Source**, select **Deploy from a branch**
5. Select the **main** branch and **/ (root)** folder
6. Click **Save**

### Step 4: Visit Your Site

After a minute or two, your site will be live at:

**https://beesonw.github.io**

### Updating the Site

Any time you make changes, push them:

```bash
git add .
git commit -m "Update portfolio"
git push
```

The site will update automatically within a few minutes.

## File Structure

```
portfolio/
  index.html          Main page
  styles.css          All styling
  script.js           Animations and interactivity
  assets/
    headshot.jpeg      Profile photo
    William_Beeson_Resume.pdf   Downloadable resume
  README.md           This file
```
