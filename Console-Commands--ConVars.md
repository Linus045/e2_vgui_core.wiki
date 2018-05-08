## Clientside
* `wire_vgui_close_all` - closes all panels created on this client
* `wire_vgui_blockplayer <Player>` - prevents that player to create vgui panels on your client
* `wire_vgui_unblockplayer <Player>` - allows the player to create vgui panels on your client again
* `wire_vgui_listblockedplayers` - prints a list of all blocked players in the console

## Serverside Convars
* `wire_vgui_maxPanels <Number>`-sets the amount of vgui panels a player can create in total
* `wire_vgui_maxPanelsPerSecond <Number>` - sets the amount of panels a player can create per second

* `wire_vgui_permissionDefault <Permission-Level>` - sets the permissions of creating vgui panels with e2
```
Permissions-Levels:
* -1  - DEFAULT:use ulx permissions (will use 1 if no ulx is installed).
*  0  - all players can create on everyone.
*  1  - players can create only on their client.
*  2  - only admins and superadmins can use it (on everyone)
```

