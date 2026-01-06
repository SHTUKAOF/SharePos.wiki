# Installation Guide

This guide will walk you through installing SharePos on your Minecraft server.

## 📋 Prerequisites

Before installing SharePos, ensure your server meets these requirements:

- **Minecraft Version:** 1.21.x
- **Server Software:** Spigot, Paper, or compatible fork
- **Java Version:** 17 or higher
- **Permissions Plugin:** Optional (LuckPerms, PermissionsEx, etc.)

## 📥 Download

### Option 1: GitHub Releases (Recommended)
1. Visit the [Releases page](https://github.com/SHTUKAOF/SharePos/releases)
2. Download the latest `SharePos-x.x.jar` file

### Option 2: Modrinth
1. Visit our [Modrinth page](https://modrinth.com/plugin/sharepos)
2. Click "Download" for the latest version

### Option 3: Build from Source
See our [Building from Source](Building-from-Source) guide.

## 🔧 Installation Steps

### Step 1: Stop Your Server
```bash
# If using screen/tmux
screen -r minecraft
# Then type: stop

# Or if running directly
# Press Ctrl+C in the server console
```

### Step 2: Upload the Plugin
1. Navigate to your server's `plugins` folder
2. Upload the `SharePos-x.x.jar` file
3. Ensure the file has proper permissions (644 or 755)

### Step 3: Start Your Server
```bash
# Start your server normally
java -jar spigot-1.21.1.jar
```

### Step 4: Verify Installation
Check your server console for this message:
```
[INFO] [SharePos] SharePos plugin enabled!
```

## ⚙️ Initial Configuration

### Default Permissions
SharePos works out of the box with these default permissions:
- All players can use `/sharepos <player>`
- Only operators can use `/sharepos all`

### Custom Permission Setup
If you're using a permissions plugin like LuckPerms:

```bash
# Give all players basic usage
/lp group default permission set sharepos.use true

# Allow trusted players to share with everyone
/lp group trusted permission set sharepos.all true

# Give moderators full access
/lp group moderator permission set sharepos.* true
```

## ✅ Testing the Installation

1. Join your server as a regular player
2. Try the command: `/sharepos help`
3. You should see the help menu
4. Test sharing coordinates with another player

## 🔄 Updating

### From Previous Version
1. Stop your server
2. Replace the old JAR file with the new one
3. Start your server
4. Check the [Changelog](Changelog) for any breaking changes

### Backup Recommendation
Always backup your server before updating:
```bash
# Create a backup
tar -czf server-backup-$(date +%Y%m%d).tar.gz /path/to/server/
```

## 🚨 Troubleshooting

### Plugin Not Loading
- Check Java version: `java -version`
- Verify server software compatibility
- Check console for error messages

### Permission Issues
- Ensure your permissions plugin is working
- Check permission node spelling
- Verify inheritance chains

### Common Errors
See our [Troubleshooting](Troubleshooting) page for detailed solutions.

## 📞 Need Help?

- **Documentation:** [SharePos Wiki](Home)
- **Bug Reports:** [GitHub Issues](https://github.com/SHTUKAOF/SharePos/issues)

---

**Next Steps:** [Configuration](Configuration) | [Commands & Usage](Commands-and-Usage)