# What To Do After Downloading This Repository ZIP

Congratulations on building your custom GitHub profile! You have two simple ways to get your repository live on GitHub:

---

## ⚡ Method A: Terminal / Git CLI (Recommended · 30 Seconds)

If you have Git installed on your computer, this is the fastest, cleanest way to push your entire profile repository in one go.

### 1. Create an Empty Repository on GitHub
1. Go to https://github.com/new
2. Name the repository exactly matching your GitHub username: **`octocat`**
3. Set visibility to **Public**.
4. ⚠️ **DO NOT check 'Add a README file'** (keep it completely empty so Git pushes cleanly without merge conflicts).
5. Click **Create repository**.

### 2. Enable Workflow Write Permissions (CRITICAL)
Before pushing, configure GitHub Actions permissions so the snake animation workflow can write to the output branch:
1. In your new repository, click the **Settings** tab.
2. In the left sidebar, click **Actions > General**.
3. Scroll down to **Workflow permissions**.
4. Select **"Read and write permissions"**.
5. Click **Save**.
*(Note: If you skip this, GitHub Actions will fail on its first run with a 403 error).*

### 3. Extract ZIP and Push with Git
1. Extract this `octocat-main.zip` archive.
2. Open your terminal or Command Prompt inside the extracted folder.
3. Run the following commands:

```bash
git init
git branch -M main
git add .
git commit -m "feat: initial profile setup"
git remote add origin https://github.com/octocat/octocat.git
git push -u origin main
```

### 4. Watch the Action Run & Verify
1. Go to the **Actions** tab in your repository.
2. The push has automatically triggered **Generate Snake Animation**!
3. Wait ~45-60 seconds for the green checkmark (or click 'Run workflow' on main).
4. Visit **https://github.com/octocat** and refresh to see your live profile!

---

## 🌐 Method B: GitHub Web Interface (No Terminal Required)

If you prefer using the browser without Git commands:

### 1. Create Repository with README
1. Go to https://github.com/new
2. Name it exactly your username: **`octocat`**
3. Set visibility to **Public**.
4. Tick **'Add a README file'**.
5. Click **Create repository**.

### 2. Enable Workflow Write Permissions First (CRITICAL)
1. In your repository, go to **Settings > Actions > General**.
2. Scroll to **Workflow permissions**, select **"Read and write permissions"**, and click **Save**.

### 3. Replace README.md
1. In your repo, click `README.md`, then click the pencil (Edit) icon.
2. Delete everything and paste the contents of the `README.md` from this zip file.
3. Click **Commit changes...** and commit to `main`.

### 4. Upload Assets
1. Click **Add file > Upload files**.
2. Drag and drop the `assets/` folder from this unzipped archive (containing banner.svg, divider.svg, avatar-frame.svg).
3. Click **Commit changes** to `main`.
*(Note: Required for the Cyber vector banner; optional for Minimal, Terminal, Resume, and Aurora themes).*

### 5. Add the Snake Workflow File
GitHub web upload skips dot-folders like `.github/`. To add the workflow:
1. Click **Add file > Create new file**.
2. In the filename box, type: `.github/workflows/snake.yml` (typing the slashes creates the folders).
3. Paste the contents of `.github/workflows/snake.yml` from this zip.
4. Commit to `main`.

### 6. Run the Workflow & Celebrate
1. Go to the **Actions** tab.
2. Click **'Generate Snake Animation'** in the left sidebar.
3. Click **Run workflow > Run workflow** on `main`.
4. Wait ~45-60s for the green checkmark.
5. Visit **https://github.com/octocat** and reload to enjoy your interactive profile!
