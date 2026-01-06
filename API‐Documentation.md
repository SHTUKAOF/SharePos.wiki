# API Documentation

Developer guide for integrating with SharePos or contributing to the project.

## 📚 Overview

SharePos provides a simple, event-driven API for developers who want to integrate coordinate sharing functionality into their plugins or extend SharePos capabilities.

## 🏗️ Project Structure

```
src/main/java/ru/sharepos/
├── SharePosPlugin.java      # Main plugin class
├── SharePosCommand.java     # Command handler & tab completion
└── ChatClickListener.java   # Event listener (extensible)
```

## 🔌 Plugin Integration

### Adding SharePos as Dependency

#### Maven
```xml
<repositories>
    <repository>
        <id>jitpack.io</id>
        <url>https://jitpack.io</url>
    </repository>
</repositories>

<dependencies>
    <dependency>
        <groupId>com.github.SHTUKAOF</groupId>
        <artifactId>SharePos</artifactId>
        <version>1.1</version>
        <scope>provided</scope>
    </dependency>
</dependencies>
```

#### Gradle
```gradle
repositories {
    maven { url 'https://jitpack.io' }
}

dependencies {
    compileOnly 'com.github.SHTUKAOF:SharePos:1.1'
}
```

#### plugin.yml
```yaml
depend: [SharePos]
# or
softdepend: [SharePos]
```

### Checking if SharePos is Available
```java
public boolean isSharePosAvailable() {
    Plugin sharePos = Bukkit.getPluginManager().getPlugin("SharePos");
    return sharePos != null && sharePos.isEnabled();
}
```

## 🎯 Core Classes

### SharePosPlugin
Main plugin class extending JavaPlugin.

```java
public class SharePosPlugin extends JavaPlugin {
    @Override
    public void onEnable() { /* ... */ }
    
    @Override
    public void onDisable() { /* ... */ }
}
```

**Key Methods:**
- `onEnable()` - Registers commands and event listeners
- `onDisable()` - Cleanup (currently minimal)

### SharePosCommand
Handles all command execution and tab completion.

```java
public class SharePosCommand implements CommandExecutor, TabCompleter {
    private final Map<UUID, Long> cooldowns = new HashMap<>();
    private final long COOLDOWN_TIME = 15000; // 15 seconds
    
    @Override
    public boolean onCommand(CommandSender sender, Command command, 
                           String label, String[] args) { /* ... */ }
    
    @Override
    public List<String> onTabComplete(CommandSender sender, Command command, 
                                    String alias, String[] args) { /* ... */ }
}
```

**Key Features:**
- Cooldown management for non-OP players
- Permission checking
- Clickable text component creation
- Tab completion for player names

## 🔧 Extending SharePos

### Custom Event Listeners

Create custom listeners to hook into coordinate sharing:

```java
@EventHandler
public void onPlayerCommand(PlayerCommandPreprocessEvent event) {
    String command = event.getMessage().toLowerCase();
    
    if (command.startsWith("/sharepos") || 
        command.startsWith("/sp") || 
        command.startsWith("/pos")) {
        
        Player player = event.getPlayer();
        // Your custom logic here
        
        // Log coordinate sharing
        getLogger().info(player.getName() + " is sharing coordinates");
        
        // Custom permission checks
        if (isInRestrictedArea(player)) {
            event.setCancelled(true);
            player.sendMessage("Cannot share coordinates in this area!");
        }
    }
}
```

### Custom Coordinate Formatting

Extend the coordinate message format:

```java
public class CustomSharePosCommand extends SharePosCommand {
    
    protected TextComponent createCoordinateMessage(Player player, Location loc) {
        // Custom formatting
        String customFormat = String.format("[%d, %d, %d] (%s)", 
            loc.getBlockX(), loc.getBlockY(), loc.getBlockZ(), 
            getCustomWorldName(loc.getWorld()));
            
        TextComponent message = new TextComponent(
            ChatColor.YELLOW + "Player " + ChatColor.GOLD + player.getName() + 
            ChatColor.YELLOW + " shared location: ");
            
        TextComponent coords = new TextComponent(ChatColor.GREEN + customFormat);
        coords.setClickEvent(new ClickEvent(ClickEvent.Action.COPY_TO_CLIPBOARD, 
            loc.getBlockX() + ", " + loc.getBlockY() + ", " + loc.getBlockZ()));
            
        // Add custom hover text
        coords.setHoverEvent(new HoverEvent(HoverEvent.Action.SHOW_TEXT,
            new ComponentBuilder(ChatColor.AQUA + "Click to copy coordinates\n" +
                               ChatColor.GRAY + "World: " + getCustomWorldName(loc.getWorld()) + "\n" +
                               ChatColor.GRAY + "Biome: " + loc.getBlock().getBiome().name())
                               .create()));
        
        message.addExtra(coords);
        return message;
    }
}
```

## 📡 Events & Hooks

### Custom Events

Create custom events for coordinate sharing:

```java
public class CoordinateShareEvent extends Event implements Cancellable {
    private static final HandlerList HANDLERS = new HandlerList();
    private boolean cancelled = false;
    
    private final Player sender;
    private final List<Player> recipients;
    private final Location location;
    
    public CoordinateShareEvent(Player sender, List<Player> recipients, Location location) {
        this.sender = sender;
        this.recipients = recipients;
        this.location = location;
    }
    
    // Getters and setters
    public Player getSender() { return sender; }
    public List<Player> getRecipients() { return recipients; }
    public Location getLocation() { return location; }
    
    @Override
    public boolean isCancelled() { return cancelled; }
    
    @Override
    public void setCancelled(boolean cancelled) { this.cancelled = cancelled; }
    
    @Override
    public HandlerList getHandlers() { return HANDLERS; }
    
    public static HandlerList getHandlerList() { return HANDLERS; }
}
```

### Listening to Custom Events

```java
@EventHandler
public void onCoordinateShare(CoordinateShareEvent event) {
    Player sender = event.getSender();
    Location loc = event.getLocation();
    
    // Log to database
    logCoordinateShare(sender, loc);
    
    // Check for spam
    if (isSpamming(sender)) {
        event.setCancelled(true);
        sender.sendMessage("You're sharing coordinates too frequently!");
    }
    
    // Custom world restrictions
    if (loc.getWorld().getName().equals("secret_world")) {
        event.setCancelled(true);
        sender.sendMessage("Cannot share coordinates from this world!");
    }
}
```

## 🛠️ Utility Methods

### Permission Utilities

```java
public class SharePosUtils {
    
    public static boolean canUseBasic(Player player) {
        return player.hasPermission("sharepos.use");
    }
    
    public static boolean canShareWithAll(Player player) {
        return player.hasPermission("sharepos.all");
    }
    
    public static boolean canBypassCooldown(Player player) {
        return player.isOp();
    }
    
    public static boolean canShareOthersCoordinates(Player player) {
        return player.isOp();
    }
}
```

### Coordinate Utilities

```java
public class CoordinateUtils {
    
    public static String formatCoordinates(Location loc) {
        return String.format("%d, %d, %d", 
            loc.getBlockX(), loc.getBlockY(), loc.getBlockZ());
    }
    
    public static String formatCoordinatesWithWorld(Location loc) {
        return String.format("%d, %d, %d (%s)", 
            loc.getBlockX(), loc.getBlockY(), loc.getBlockZ(), 
            loc.getWorld().getName());
    }
    
    public static double getDistance(Location loc1, Location loc2) {
        if (!loc1.getWorld().equals(loc2.getWorld())) {
            return Double.MAX_VALUE;
        }
        return loc1.distance(loc2);
    }
}
```

## 🔍 Testing & Development

### Unit Testing Setup

```java
@ExtendWith(MockitoExtension.class)
class SharePosCommandTest {
    
    @Mock
    private Player mockPlayer;
    
    @Mock
    private Server mockServer;
    
    private SharePosCommand command;
    
    @BeforeEach
    void setUp() {
        command = new SharePosCommand();
        when(mockPlayer.getServer()).thenReturn(mockServer);
    }
    
    @Test
    void testBasicPermissionCheck() {
        when(mockPlayer.hasPermission("sharepos.use")).thenReturn(true);
        assertTrue(SharePosUtils.canUseBasic(mockPlayer));
    }
}
```

### Integration Testing

```java
public class SharePosIntegrationTest {
    
    @Test
    void testCoordinateSharing() {
        // Setup test server environment
        TestServer server = new TestServer();
        Player player1 = server.createPlayer("TestPlayer1");
        Player player2 = server.createPlayer("TestPlayer2");
        
        // Grant permissions
        player1.addPermission("sharepos.use");
        
        // Execute command
        server.executeCommand(player1, "sharepos TestPlayer2");
        
        // Verify message was sent
        List<String> messages = player2.getReceivedMessages();
        assertTrue(messages.stream().anyMatch(msg -> 
            msg.contains("TestPlayer1 shared location")));
    }
}
```

## 📦 Building Custom Versions

### Forking SharePos

1. Fork the repository on GitHub
2. Clone your fork locally
3. Make your modifications
4. Update version numbers
5. Build and test

### Custom Build Configuration

```xml
<!-- pom.xml modifications -->
<groupId>com.yourserver</groupId>
<artifactId>CustomSharePos</artifactId>
<version>1.1-custom</version>

<properties>
    <maven.compiler.source>17</maven.compiler.source>
    <maven.compiler.target>17</maven.compiler.target>
</properties>
```

### Adding Dependencies

```xml
<dependencies>
    <!-- SharePos base -->
    <dependency>
        <groupId>org.spigotmc</groupId>
        <artifactId>spigot-api</artifactId>
        <version>1.21.1-R0.1-SNAPSHOT</version>
        <scope>provided</scope>
    </dependency>
    
    <!-- Your additional dependencies -->
    <dependency>
        <groupId>net.luckperms</groupId>
        <artifactId>api</artifactId>
        <version>5.4</version>
        <scope>provided</scope>
    </dependency>
</dependencies>
```

## 🤝 Contributing

### Code Style Guidelines

- Use 4 spaces for indentation
- Follow Java naming conventions
- Add JavaDoc comments for public methods
- Keep methods under 50 lines when possible
- Use meaningful variable names

### Pull Request Process

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Add tests if applicable
5. Update documentation
6. Submit pull request

---

**Related Pages:** [Building from Source](Building-from-Source) | [Contributing](Contributing) | [Support](Support)