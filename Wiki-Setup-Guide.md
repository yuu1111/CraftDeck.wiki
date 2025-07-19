# GitHub Wiki Setup Guide

This guide explains how to set up and maintain the CraftDeck GitHub Wiki.

## Initial Wiki Setup

1. **Enable Wiki on GitHub**
   - Go to [CraftDeck Settings](https://github.com/yuu1111/CraftDeck/settings)
   - Scroll to "Features" section
   - Check the "Wikis" checkbox
   - Save changes

2. **Create First Wiki Page**
   - Navigate to [CraftDeck Wiki](https://github.com/yuu1111/CraftDeck/wiki)
   - Click "Create the first page"
   - Enter any content (can be "Initial page" - will be replaced)
   - Click "Save Page"

## Synchronizing Documentation

We maintain documentation in the main repository's `docs/` folder and sync it to the Wiki.

### Automatic Sync Script

Use the PowerShell script to sync documentation:

```powershell
# From project root
.\scripts\Sync-DocsToWiki.ps1
```

### Manual Sync Process

1. **Clone Wiki Repository**
   ```bash
   git clone https://github.com/yuu1111/CraftDeck.wiki.git wiki-temp
   ```

2. **Copy Documentation Files**
   - Copy `README.md` → `wiki-temp/Home.md`
   - Copy `README-JP.md` → `wiki-temp/Home-(日本語).md`
   - Copy `docs/*.md` → `wiki-temp/`

3. **Commit and Push**
   ```bash
   cd wiki-temp
   git add .
   git commit -m "Update documentation"
   git push origin master
   ```

## Wiki Structure

### Page Naming Conventions
- Main page: `Home.md`
- Japanese main page: `Home-(日本語).md`
- Other pages: Use descriptive names with hyphens

### Sidebar Navigation
The `_Sidebar.md` file provides navigation. Update it when adding new pages:

```markdown
# CraftDeck Wiki

## Getting Started
* [[Home]]
* [[Home (日本語)|Home-(日本語)]]

## Documentation
* [[User Guide|User-Guide]]
* [[Developer Guide|Developer-Guide]]
```

## Best Practices

1. **Keep Source in Main Repo**: Always edit documentation in the main repository's `docs/` folder
2. **Regular Sync**: Run sync script after documentation updates
3. **Consistent Formatting**: Use the same Markdown style across all documentation
4. **Version Tracking**: Wiki commits reference the main repo commit hash

## Troubleshooting

### Wiki Not Found Error
- Ensure Wiki is enabled in repository settings
- Create at least one page through GitHub web interface

### Permission Denied
- Check you have write access to the repository
- Ensure your Git credentials are configured correctly

### Sync Conflicts
- Pull latest changes from wiki before syncing
- Resolve conflicts manually if needed