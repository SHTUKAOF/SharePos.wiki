# Frequently Asked Questions

Common questions and answers about SharePos plugin.

## 🚀 General Questions

### Q: What Minecraft versions does SharePos support?
**A:** SharePos is designed for Minecraft 1.21.x servers running Spigot, Paper, or compatible forks. It may work on newer versions but is not guaranteed.

### Q: Does SharePos work with Bedrock Edition players?
**A:** Yes, when using Geyser plugin for cross-platform support. However, coordinate copying may not work on mobile devices.

### Q: Is SharePos compatible with other plugins?
**A:** Yes! SharePos is designed to be lightweight and compatible with most plugins. It works well with permission plugins like LuckPerms, PermissionsEx, and others.

### Q: Does SharePos store any data?
**A:** No, SharePos doesn't create any configuration files or databases. All settings are handled through permissions and the plugin.yml file.

## ⚙️ Installation & Setup

### Q: The plugin isn't loading. What should I check?
**A:** Verify these common issues:
1. Java version (requires Java 17+)
2. Server software compatibility (Spigot/Paper 1.21.x)
3. Correct file placement in `plugins/` folder
4. Check console for error messages

### Q: How do I give players permission to use SharePos?
**A:** Grant the `sharepos.use` permission for basic usage, or `sharepos.all` for broadcasting to everyone. See our [Permissions](Permissions) guide for details.

### Q: Can I change the cooldown time?
**A:** Currently, the cooldown is hardcoded to 15 seconds. This may become configurable in future versions.

## 🎮 Usage Questions

### Q: Why can't I use `/sharepos all`?
**A:** You need the `sharepos.all` permission. By default, only server operators have this permission to prevent coordinate spam.

### Q: The coordinates aren't copying when I click them. Why?
**A:** This can happen due to:
- Client-side issues (try restarting Minecraft)
- Bedrock Edition limitations (copying doesn't work on mobile)
- Outdated client version

### Q: Can operators share other players' coordinates?
**A:** Yes! Operators can use `/sharepos <player> all` to share any player's coordinates with everyone.

### Q: Why is there a cooldown?
**A:** The 15-second cooldown prevents coordinate spam in chat. Server operators bypass this cooldown automatically.

## 🔧 Technical Questions

### Q: How do I build SharePos from source?
**A:** See our [Building from Source](Building-from-Source) guide. You'll need Java 17+ and Maven.

### Q: Can I modify SharePos for my server?
**A:** Yes! SharePos is open-source under the MIT License. You can modify and redistribute it freely.

### Q: Does SharePos affect server performance?
**A:** No, SharePos is extremely lightweight with minimal performance impact. It only processes commands when used.

### Q: How do I update SharePos?
**A:** Simply replace the old JAR file with the new one and restart your server. Check the [Changelog](Changelog) for any breaking changes.

## 🚨 Troubleshooting

### Q: Players get "You don't have permission" errors
**A:** Check your permission plugin configuration:
1. Ensure `sharepos.use` is granted to players
2. Verify permission inheritance is working
3. Check for typos in permission nodes

### Q: Coordinates show but aren't clickable
**A:** This usually indicates:
- Outdated server version
- Client compatibility issues
- Chat plugin conflicts

### Q: The plugin loads but commands don't work
**A:** Try these steps:
1. Check `/plugins` to confirm SharePos is enabled
2. Verify command syntax: `/sharepos help`
3. Check console for error messages
4. Test with operator permissions first

### Q: Can I disable SharePos in certain worlds?
**A:** Use world-specific permissions with your permission plugin:
```bash
# LuckPerms example
/lp user <player> permission set sharepos.use false world=pvp_world
```

## 🎯 Feature Requests

### Q: Can you add a GUI for coordinate management?
**A:** This is being considered for future versions. Please create a feature request on our [GitHub Issues](https://github.com/SHTUKAOF/SharePos/issues) page.

### Q: Will you add coordinate bookmarks/waypoints?
**A:** SharePos focuses on sharing coordinates, not storing them. Consider using a dedicated waypoint plugin alongside SharePos.

### Q: Can you add support for older Minecraft versions?
**A:** We focus on current versions, but community contributions for backports are welcome!

### Q: Will there be a configuration file?
**A:** A config file for cooldown times and message customization is planned for future releases.

## 📞 Getting Help

### Q: Where can I report bugs?
**A:** Report bugs on our [GitHub Issues](https://github.com/SHTUKAOF/SharePos/issues) page with:
- Server version and software
- SharePos version
- Error messages (if any)
- Steps to reproduce

### Q: How can I get support?
**A:** Multiple support channels are available:
- **Documentation:** [SharePos Wiki](Home)
- **Bug Reports:** [GitHub Issues](https://github.com/SHTUKAOF/SharePos/issues)

### Q: Can I contribute to SharePos development?
**A:** Absolutely! Check our [Contributing](Contributing) guide for information on:
- Code contributions
- Documentation improvements
- Translation help
- Bug testing

## 💡 Tips & Tricks

### Q: Any tips for server administrators?
**A:** Here are some best practices:
1. **Limit `sharepos.all`** to trusted players to prevent spam
2. **Use permission groups** for easy management
3. **Monitor usage** in busy servers
4. **Educate players** about the click-to-copy feature
5. **Consider world restrictions** for PvP areas

### Q: How can I integrate SharePos with other plugins?
**A:** SharePos works well with:
- **Permission plugins** (LuckPerms, PermissionsEx)
- **Chat plugins** (EssentialsX Chat, ChatControl)
- **World management** (Multiverse, WorldGuard)
- **Cross-platform** (Geyser, Floodgate)

---

**Still have questions?** Check our [Support](Support) page or join our Discord community!

**Related Pages:** [Installation Guide](Installation-Guide) | [Troubleshooting](Troubleshooting) | [Support](Support)