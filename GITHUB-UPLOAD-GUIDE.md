# GitHub Upload Guide

Suggested repository name: `coffeehub-responsive-coffee-shop`

Suggested short description:

> CoffeeHub responsive coffee shop website prototype with customer-facing and sample admin interfaces, plus system-analysis documentation.

## Before making the repository public

Review `docs/ATTRIBUTION-AND-ASSET-NOTES.md`. The supplied archives contain image assets that are identical to those in the separate tutorial archive. Verify that you have permission to publish those images or replace them with your own / properly licensed images first. If you are not sure, create the repository as **Private** initially.

## Upload using the GitHub website

1. Sign in to GitHub.
2. Select **New repository**.
3. Enter `coffeehub-responsive-coffee-shop` as the repository name.
4. Choose **Private** until the image rights have been checked; you can change visibility later.
5. Create the repository without adding a README (this folder already contains one).
6. Extract this ZIP and open the `CoffeeHub-Project` folder.
7. On the new GitHub repository, choose **Add file → Upload files**.
8. Drag the contents of the `CoffeeHub-Project` folder into the upload area (upload the files and folders, not the outer ZIP file).
9. Commit the upload with the message `Add CoffeeHub front-end prototype and project documentation`.

## Upload using Git in the VS Code terminal

Run these commands from inside the extracted `CoffeeHub-Project` folder after creating the empty GitHub repository:

```bash
git init
git add .
git commit -m "Add CoffeeHub front-end prototype and documentation"
git branch -M main
git remote add origin https://github.com/shihabpatowary163-bit/coffeehub-responsive-coffee-shop.git
git push -u origin main
```

If Git reports that `origin` already exists, check `git remote -v` before changing it. Do not paste GitHub passwords or personal access tokens into chat.
