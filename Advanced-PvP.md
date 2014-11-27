The "advanced_pvp" script is an extended version of cuwo's default pvp script and is based on CuBolt.

## Features
All features can be enabled/disabled/modified on the fly while the server is running using commands.
- Switching pvp on and off
- Setting the way players are displayed when pvp is enabled (still players, friendly entities, hostile entities)
- Gaining XP on kill
- Kill notifications

## Commands
### /pvp
Displays whether pvp is enabled.

### /enablepvp, /disablepvp
Enables or disables pvp, admin only.

### /togglepvp
Toggles pvp, admin only.

### /notifyonkill
Displays whether kills are notified. The notification is a chat message.

### /enablenotifyonkill, /disablenotifyonkill
Enables or disables kill notifications, admin only.

### /togglenotifyonkill
Toggles whether kill notifications are made, admin only.

### /gainxp
Displays whether xp is gained on kill.

### /enablegainxp, /disablegainxp
Enables or disables XP gaining on kill, admin only.

### /togglegainxp
Toggles whether XP is gained on kill, admin only.

### /pvpdisplaymode
Displays the current mode players are displayed in if pvp is enabled.

### /setpvpdisplaymode {mode}
Sets the display mode when pvp is active. mode can be one of these: friendlyplayer, friendly, hostile
This command can be executed by admins only.