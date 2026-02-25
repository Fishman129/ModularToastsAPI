<img width="400" height="400" alt="ModularToastsLogo" src="https://github.com/user-attachments/assets/3d1e74bd-a8bc-4a47-8c61-1c4c7a2d646d" />

Modular Toasts provides a simple API to create and send custom notifications.

Important: Two-Jar System
Because Minecraft uses mapped names in dev environments and obfuscated names in runtime, this project generates two jars:

• modulartoasts-<version>.jar → Player / Server jar
• modulartoasts-<version>-dev.jar → Development jar

Use the correct jar:

Development workspace → use the -dev.jar
CurseForge / modpacks / servers → use the normal jar

Using the player jar in a dev workspace will cause NoSuchFieldError crashes.

How To Add It To Your Mod (Without Maven)
Recommended Setup:

Place the development jar inside your mod:

YourMod
└── libs
  └── modulartoasts-<version>-dev.jar

In your build.gradle:

repositories
 flatDir { dir "libs" }

dependencies
 compileOnly fg.deobf(files("libs/modulartoasts-<version>-dev.jar"))
 runtimeOnly fg.deobf(files("libs/modulartoasts-<version>-dev.jar"))

Add dependency in your mods.toml:

[[dependencies.yourmodid]]
modId="modulartoasts"
mandatory=true
versionRange="[1.0.0,)"
ordering="NONE"
side="BOTH"

Developer Guidelines

 

Server-Side Safe Usage
 

Never call client-only classes from server logic.

 

When sending a notification from the server, use:

 

Network.sendNotification(ServerPlayer player, Notification notification)

 

The API handles delivery to the client safely.

 

 

Client-Only Usage
 

If you are already on the client thread:

 

NotificationQueue.enqueue(notification);

 

 

Thread Safety
 

Notifications must be sent from the main thread.

 

The network handler safely enqueues notifications on the client thread automatically.

 

 

Preventing Spam
 

For rapid events (XP, skills, ticks, etc.):

 

Use:
mergeable = true

 

This prevents flooding the UI.

 

Creating Notifications
Import:

import com.fishguy129.modulartoasts.api.Notifications;

Create a basic custom notification:

Notification n = Notifications.custom(
 "Quest Complete!",
 "You defeated the boss",
 null,
 new ItemStack(Items.DIAMOND),
 80,
 null,
 null,
 false
);

Send it to a player (recommended server → client):

Network.sendNotification(player, n);

Built-In Notification Presets
I recommend using the Custom preset, but here are some pre-built ones!

Skill Gain
Notifications.skillGain("Mining", 5, null);
• “Skill Up!”
• Short duration
• Mergeable

Loot Crate Spawn
Notifications.lootCrateSpawn("Supply Crate", null);
• “World Event” styling
• Epic tier visuals

Auction Sold
Notifications.auctionSold(itemStack, price, "$", null);
• Auto currency formatting
• Rare tier styling

Customization Options
Every notification supports:

Content
• Title
• Message
• Optional value line
• Optional ItemStack icon

Timing
• Custom duration (ticks)

Theme
• Default theme
• Fully custom ARGB colors
 Accent
 Background
 Title
 Text
 Outline

Sound
• Optional SoundEvent

Spam Control
• mergeable = true

Display Behavior
• Anchor position
• Max visible count
• Priority
• Stack or replace

Server Compatibility
• Safe on dedicated servers
• UI renders only on client
• Uses packets for server → client delivery
