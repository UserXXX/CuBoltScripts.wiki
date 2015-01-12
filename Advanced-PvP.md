The "advanced_pvp" script is an extended version of cuwo's default pvp script and is based on CuBolt.

## Features
All features can be enabled/disabled/modified on the fly while the server is running using commands.
- Setting the way players are displayed, this also determines whether pvp is enabled (still players, friendly entities, hostile entities, damagable players)
- Gaining XP on kill
- Kill notifications

## Commands
### /relationmode
Displays the current relation mode.

### /setrelationmode {mode}
Sets the way (mode) players are displayed. Possible values for 'mode' are:
- friendly_player: The default Cube World setting
- friendly: The default Cube World setting, except that players are not shown on the map.
- hostile_player: Shows players on the map and displays them as normal but it is possible to damage each other.
- hostile: Displays players as hostile entities, they are not shown on the map.
- neutral: Same as friendly except that it is possible to damage each other.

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