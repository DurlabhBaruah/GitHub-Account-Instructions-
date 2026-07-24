# GitHub-Account-Instructions-
# Godot Game Project – GitHub Setup Guide

This guide walks through setting up a **private** GitHub repository for a Godot game project, uploading the project, inviting collaborators, and keeping everyone's work in sync.

---

## 1. Create a Private Repository

1. Go to [github.com](https://github.com) and log in (e.g. `DurlabhBaruah`).
2. Tap the **+** icon (top right) → **New repository**.
3. Fill in the details:
   - **Repository name**: e.g. `my-godot-game`
   - **Description**: short summary of the project (optional)
   - **Visibility**: select **Private** ⚠️ (this is the important part — only you and invited people can see it)
   - **Initialize with a README**: check this box so the repo isn't empty
   - **.gitignore**: choose the **Godot** template from the dropdown if available (it excludes engine-generated files you don't want tracked)
4. Tap **Create repository**.

---

## 2. Add People (Collaborators)

Since the repo is private, only invited collaborators can view or push code.

1. Open your repository.
2. Go to **Settings** (you may need to tap the menu icon ☰ on mobile to find it).
3. Select **Collaborators and teams** (under "Access").
4. Tap **Add people**.
5. Enter their GitHub username or the email tied to their GitHub account.
(search:- DurlabhBaruah)
6. Choose their role:
   - **Write** – can push code, create branches (good for teammates)
   - **Maintain** – Write + manage some repo settings
   - **Admin** – full control, including deleting the repo
7. Send the invite. The person will get an email/notification and must **accept** it before they can access the repo.

> 💡 Tip: For a small game dev team, "Write" access is usually enough.
---

## 3. Upload Your Godot Project

You have two main options: the GitHub web/app uploader, or Git on a computer (recommended for ongoing development).

### Option A — Quick upload via GitHub website/app
1. Open the repo → **Add file** → **Upload files**.
2. Drag/select your Godot project folder contents (project.godot, scenes, scripts, assets, etc.).
3. Scroll down, add a short commit message like `Initial project upload`.
4. Tap **Commit changes**.

> ⚠️ This method is fine for a first upload but is clunky for ongoing work since it doesn't handle folders well on all devices.

### Option B — Git via computer (recommended for real development)
1. Install [Git](https://git-scm.com/) and open a terminal in your Godot project folder.
2. Initialize and connect the repo:
   ```bash
   git init
   git remote add origin https://github.com/DurlabhBaruah/my-godot-game.git
   ```
3. Add a `.gitignore` for Godot (skip if you already added one when creating the repo):
   ```
   .godot/
   .import/
   export.cfg
   export_presets.cfg
   *.translation
   ```
4. Stage, commit, and push:
   ```bash
   git add .
   git commit -m "Initial project upload"
   git branch -M main
   git push -u origin main
   ```

---

## 4. Updating the Project (After Changes)

Every time you or a collaborator makes changes:

```bash
git pull                      # get latest changes first
git add .                     # stage your changes
git commit -m "Describe what you changed"
git push                      # send changes to GitHub
```

**Best practices:**
- Always `git pull` before you start working, to avoid conflicts.
- Write clear commit messages (e.g. `"Add player jump mechanic"`, not `"update"`).
- Consider using **branches** for new features, then merging via a **Pull Request**:
  ```bash
  git checkout -b feature/new-level
  # make changes, commit, push
  git push -u origin feature/new-level
  ```
  Then open a Pull Request on GitHub to merge it into `main`.

---

## 5. Collaborator Workflow (For People You Invite)

Once a collaborator accepts the invite, they should:

1. Clone the repo:
   ```bash
   git clone https://github.com/DurlabhBaruah/my-godot-game.git
   ```
2. Open the folder in Godot (`project.godot` file).
3. Follow the same `pull → edit → add → commit → push` cycle above.

---

## 6. Common Godot-Specific Tips

- **Never commit the `.godot/` cache folder** — it's regenerated automatically and can cause merge conflicts.
- **Large assets** (audio, video, big textures) may need [Git LFS](https://git-lfs.github.com/) if the repo grows large.
- **Scene/resource conflicts**: Godot's `.tscn`/`.tres` files are text-based, so Git can usually merge them, but two people editing the *same* scene at once can still cause conflicts — communicate with your team.

---

## Quick Reference

| Task | Command |
|---|---|
| Get latest changes | `git pull` |
| Stage changes | `git add .` |
| Commit changes | `git commit -m "message"` |
| Upload changes | `git push` |
| Create new branch | `git checkout -b branch-name` |
| Clone repo | `git clone <repo-url>` |
