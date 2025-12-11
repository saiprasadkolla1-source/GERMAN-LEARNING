GERMAN LEARNING APP - GITHUB TEMPLATE
=====================================

This repository is prepared to be used as a GitHub Template repository.
Follow the steps below to make it a one-click "Use this template" repo:

1. Create a new repository on GitHub under your account (do not initialize with README).
   Example name: `german-learning-app-template`

2. Upload all files from this folder to the new repository (you can drag-and-drop the ZIP contents
   or push via git).

   Or, from your local machine:
     unzip german_webview_template.zip
     cd german_webview_template_repo
     git init
     git add .
     git commit -m "Add template files"
     git branch -M main
     git remote add origin https://github.com/<your-username>/german-learning-app-template.git
     git push -u origin main

3. Make the repo a **Template repository**:
   - Go to GitHub web UI for the repository.
   - Click "Settings" → "General" → Scroll to "Template repository" and check "Template repository".
   - Save changes.

4. Now anyone (including you) can click **Use this template** → **Create a new repository** to make a copy.
   - The new repo will include Git history starting fresh, and the CI workflow `.github/workflows/android-build.yml`
     will run automatically if pushed to `main`.

NOTES:
- The included GitHub Actions workflow builds a debug APK (assembleDebug) and uploads it as an artifact.
- If you want the workflow to build a signed release, add a keystore and update the workflow to use GitHub Secrets.
- The original HTML file included in `app/src/main/assets/` is preserved. fileciteturn0file0

That's it — the repository is now "one-click" ready after you enable the Template setting on GitHub.
